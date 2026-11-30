# divider

A PostgreSQL-backed job queue for [Quarz](https://github.com/quarz-lang/quarz),
on [rotor](https://github.com/quarz-lang/rotor). Jobs are rows of
`divider_jobs`, inserted in your transactions and run by workers in Quarz
tasks: Oban's and Solid Queue's shape (no Redis). Named after the
frequency divider of a quartz movement, which turns the crystal's
oscillation into the pulses that drive the hands.

```toml
# Cog.toml of an application
[dependencies]
Divider = { git = "https://github.com/quarz-lang/divider", branch = "main" }
```

The API reference is at <https://divider.api.quarz.dev>.

The design is [divider#1](https://github.com/quarz-lang/divider/issues/1),
its comments the decisions taken while it was built.

## The schema

[Divider::Migrations.all] are rotor migrations (`divider_jobs`, and
`divider_cron` for the cron entries): add them to your migrator's list.

```crystal
def migrate(repo: Rotor::Repo, app: Array[Type[Rotor::Migration]]) -> Void
  Rotor::Migrator.new(repo, app + Divider::Migrations.all).migrate
end
```

**Upgrading.** A version that adds a migration needs it run before the
new code runs. `20261108000003` (`AddTrace`, divider#54) adds the
nullable column `divider_jobs.trace`, where a job will keep the trace
context it was enqueued in. It is NULL until divider reports to the
standard `Trace` module. The order:

1. Run the migrations (`Divider::Migrations.all` includes it). The
   column is added without rewriting the table.
2. Deploy the new enqueuers and workers, in any order.

An old worker ignores the column, and a new one reads NULL from rows
inserted before. Against a database without the migration, a new
enqueue raises `Divider::Error` and a new worker refuses to start; both
name the migration to run.

## Jobs

```crystal
data WelcomeArgs = (user_id: Int, template: String = "welcome")

class SendWelcome < Divider::Job
  queue :mail                    # default :default
  max_attempts 10                # default 20
  timeout 2.minutes              # an attempt longer than that fails
  job_args WelcomeArgs           # the arguments: a data type of the class's own
  unique by: [:user_id], period: 1.hour

  def perform(args: WelcomeArgs, job: Divider::Context) -> Void
    # job.repo: a repository over the worker's pool
  end
end

class Cleanup < Divider::Job
  override def perform(job: Divider::Context) -> Void
    job.repo.exec("DELETE FROM sessions WHERE expires_at < now()")
  end
end

def signup(repo: Rotor::Repo) -> Void
  repo.transaction do |tx|
    # ... insert the user ...
    SendWelcome.enqueue(repo: tx, user_id: 42)               # exists once tx commits
    nil
  end
  SendWelcome.enqueue(repo: repo, user_id: 42, after: 10.minutes, priority: 1)
  SendWelcome.enqueue_args(repo: repo, args: WelcomeArgs.new(42, "again"))
  job = Cleanup.enqueue(repo, at: Time.utc(2026, 12, 1))     # Divider::Enqueued(id, state, scheduled_at)
  Divider.cancel(repo, job.id)                               # :cancelled, :requested (running) or nil
end
```

- `enqueue` inserts the row and notifies the workers (`pg_notify`) in one
  statement, in the repository's transaction when it is bound to one: the
  job exists, and a worker hears of it, only once that commits. `at:` is a
  time, `after:` a delay from the database's now; `priority:` 0 (first) to
  9, 5 by default.
- Traced (`Divider::Trace`'s doc lists what is reported): an enqueue is one `divider.enqueue` operation, and the job's attempts are its children.
  - divider's own statements run in `Trace.quiet`, the enqueue's `INSERT` and its `pg_notify` included (divider#64). So an enqueue shows no database operations of its own; their time is the `divider.enqueue` operation's.
  - The caller's own statements, in its transaction, are traced as before.
- A job with `job_args` is enqueued with keywords: `repo:`, its arguments
  (optional where the data type has a default), and the scheduling ones;
  an argument named `repo`, `at`, `after` or `priority` is refused. Those
  keywords have the fields' declared types in full (`ids: Array[Int]`,
  `note: String?`), and `enqueue_all`'s `args:` is an [Array] of the
  `Args` type, so a call with a value of another type does not compile
  (#33). `job_args` checks a field's encodability by its outer class
  only; a stored value that does not fit (a row written by an older
  deploy) is found when the worker decodes the job
  ([Divider::ArgsError], discarded, the error naming where: a deploy that
  changes an `Args` type should add fields with defaults). `enqueue_args` takes an `Args` value,
  checked fully. The argument-less `enqueue(repo)` a job with `job_args`
  inherits raises [ArgumentError]. The `Args` type cannot have type
  parameters: `job_args Boxed[Int]` for a generic `data Boxed[T]` is a
  compile error (#50); a field of a generic type with its arguments
  written (`ids: Array[Int]`, `inner: Inner[Int]`) is fine.
- `unique` keeps one live job (scheduled, available, running, or failed
  with a retry pending) per class, values of the `by` arguments (fields
  without a default), and `period` (by the database's clock); `enqueue`
  gives the live one's [Divider::Enqueued] instead of inserting. Under REPEATABLE
  READ or SERIALIZABLE it may raise a serialization failure: retry the
  transaction.
- `perform` returning ends the job `completed`; [Divider::Discard] discards
  it; `Divider::Snooze.new(10.minutes)` puts it off without counting the
  attempt; any other exception, or the `timeout`, fails the attempt,
  recorded in the row's `errors` and retried after `attempt ** 4 + 15`
  seconds plus up to 30 (or what the job's `def self.retry_in(attempt:
  Int, error: Exception) -> Duration` says), until `max_attempts`, then
  discarded.
- [Divider.cancel] cancels a scheduled, available or failed job; a running
  one is asked to stop: it sees `job.cancel_requested?` and raises
  [Divider::Cancelled] (the job ends `cancelled`), or finishes anyway
  (`completed`, the request kept in `cancelled_at`).

## Running jobs

```crystal
worker = Divider::Worker.new(ENV["DATABASE_URL"], jobs: [SendWelcome, Cleanup],
                             queues: {default: 10, mail: 5})
Signal.trap(:TERM) { worker.shutdown(25.seconds) }
worker.run      # or Task.spawn { worker.run } beside an HTTP server
# Divider.serve(url, jobs: ..., queues: ...): the same as a process's main (TERM/INT).
```

- The database is a URL or a [PG::Config] (`Worker.new(config, ...)`,
  `Divider.serve(config, ...)`): a password from elsewhere than the URL,
  TLS settings given as keywords. `inspect` shows where the database is,
  never its password.
- The worker opens connections as they are needed and closes those idle
  for 5 minutes: the jobs' pool (`job.repo`, at most `pool_size:`, 10
  by default), a pool for its own statements (fetching, recording, the
  heartbeat, cron: the concurrency plus 2, at most 16), and a connection that listens for `enqueue`'s
  notifications, opened again if it is lost; it also polls every `poll`
  (1 second) for scheduled jobs. A job holds a connection only while a
  statement runs, or for the whole of a `job.repo.transaction`: a queue
  of many jobs waiting on something else needs few connections.
- `shutdown(grace)` stops fetching and gives the running jobs `grace` to
  finish; those still running are cancelled and go back to `available`,
  the attempt not counted (or to `cancelled`, when that was asked). A
  second `shutdown` (a second Ctrl-C to [Divider.serve]) cancels them at
  once.
- Every 30 seconds a worker marks its running jobs alive; one worker at a
  time (an advisory lock) gives back the running jobs of a worker silent
  for 5 minutes, and deletes completed jobs after 7 days, discarded and
  cancelled ones after 30 (`keep_completed:`, `keep_discarded:`; 0 deletes
  completed jobs at once).
- A worker fetches only the classes in its `jobs` and never touches the
  others: every worker running a queue should know all of that queue's
  classes, and queues are how work is split between workers of different
  kinds. A row whose class no deploy knows any more stays `available`
  until [Divider.cancel] removes it.
- `on_error:` and `on_event:` ([Divider::Event]: started, completed,
  failed, discarded, snoozed, cancelled, rescued, with durations) receive
  what happens; without `on_error`, errors are printed to standard error.
- Each worker's `node` must differ from the others' running at the same
  time (the default adds a random suffix to `HOSTNAME` and the pid).

### Jobs that need something from the application

A job takes what it needs (a client, a cache) in its own `initialize`,
and the worker is given a factory for its class, which it calls for each
attempt instead of `new`:

```crystal
class Deliver < Divider::Job
  @client: HTTP::Client

  def initialize(@client: HTTP::Client)
  end

  override def perform(job: Divider::Context) -> Void
    @client.get("https://example.com/ping")
  end
end

client = HTTP::Client.new
worker = Divider::Worker.new(ENV["DATABASE_URL"], jobs: [Cleanup, Deliver],
                             factories: [Divider.factory(Deliver) { Deliver.new(client) }])
```

- A job none of whose `initialize`s can be called without arguments
  needs a factory: `Divider::Job` declares it for the class (its
  `inherited` hook), as the `needs_factory` statement does. A worker (or
  `Testing.drain`) given such a class without its factory raises
  `ArgumentError` at once ("Deliver needs a factory (its `new` takes
  arguments, or it declares `needs_factory`): pass
  Divider.factory(Deliver) { ... } in factories:"). A subclass inherits
  it, whatever its own `initialize` takes.
- `needs_factory` is unnecessary for such a class, and still accepted.
  A job writes it when its `initialize` takes no argument but requires
  a block, which the hook cannot tell from one taking nothing (the
  block is not among the constructor's parameters). Without it, the
  checker refuses such a job's `initialize`: it does not take the
  arguments of `new` in `Divider::Job.new_job` (no block). A job whose
  `new` takes no argument may also write it to be made by a factory
  only.
- `Divider.factory(Deliver) { ... }` must give a `Deliver`: a block giving
  another class does not compile, and an instance of a subclass fails the
  attempt. A class without a factory is made with `new`; one that
  does not need a factory may be given one too. A factory
  is for a class in `jobs:`, one per class (`ArgumentError` otherwise).
- The factory is called once per attempt, in the attempt's task: inside
  the job's `timeout`, stopped by `shutdown` as `perform` is. One that
  raises fails the attempt as a raising `perform` does.
- Attempts run in tasks of their own, so the block is `shareable`: what
  it captures must be Shareable, and every attempt shares it, several at
  once (an `HTTP::Client` is Shareable; a value the attempts update goes
  in an `Atom`). A `Rotor::Repo` is not Shareable and cannot be captured:
  a job queries through `job.repo`.
- `Divider.serve` and `Divider::Testing.inline`/`drain` take the same
  `factories:` (see Testing).

## Recurring jobs

```crystal
cron = Divider::Cron.new([Divider::Cron.entry("*/5 * * * *", Cleanup),
                          Divider::Cron.entry("0 3 * * *", SendWelcome, user_id: 1, template: "digest")])
Divider::Worker.new(url, jobs: [Cleanup, SendWelcome], queues: {default: 10, mail: 5}, cron: cron).run
```

Five-field expressions in UTC (`@hourly`, `@daily` and the like too). A
worker checks every 15 seconds, by the database's clock, and each entry
is enqueued once per due minute however many workers check (a worker
enqueues entries whose classes it does not run as well: another worker
of their queue runs them). **A minute no
worker checked (every worker stopped) is not made up afterwards.** An
entry's arguments are keywords, encoded when the entry is made and
checked when the job is decoded.
`Divider::Cron.entry("0 * * * *", Cleanup, run_on_start: true)` also
enqueues the entry at a worker's first check, due or not: once for that
minute however many workers start in it (a worker starting in a later
minute enqueues it again; with `unique`, a live one is not doubled),
then on its schedule.

## Testing

```crystal
class SignupTest < Test::Case
  include Divider::Testing::Assertions

  def test_welcome_is_enqueued
    Divider::Testing.fake do
      signup(repo)
      assert_enqueued(SendWelcome, user_id: 42)   # the arguments given, as JSON
    end
  end

  def test_cleanup_runs
    Divider::Testing.inline(repo) { Cleanup.enqueue(repo) }   # run as it is enqueued
    Divider::Testing.drain(repo, jobs: [Cleanup])             # or: run what is due, once
  end
end
```

- `fake` records enqueues ([Divider::Testing.enqueued]) instead of
  inserting them.
- `inline(repo)` runs each job as it is enqueued, in the test's task; one
  enqueued in a transaction runs at the next enqueue outside one, or when
  the block ends (a rolled-back one never). Jobs run as a worker runs them:
  a [Divider::Snooze] leaves the job scheduled. A job enqueued `at:` or `after:` a
  time runs at once too; a unique enqueue that gives back a live job runs
  nothing.
- Under `fake`, `unique` is not applied: each enqueue is recorded.
- `drain(repo, jobs:)` runs the jobs of those classes due now, once.
- `inline(repo, factories: [...])` and `drain(repo, jobs:, factories: [...])`
  make the jobs with the factories given, as a worker does: a test gives
  its doubles (`Divider.factory(Deliver) { Deliver.new(FakeClient.new) }`).
  `inline`'s are kept with the rest of its process-wide state until its
  block ends; tests that run at once give theirs to `drain`.
- `fake` and `inline` set a mode for the whole process: they are not for
  tests run in parallel (`quarz test --parallel`).

## In a bezel application

- Add [Divider::Migrations.all] to the migrations `Bezel.main` runs:
  `migrations: Shop::Migrations.all + Divider::Migrations.all` in
  `src/main.qz`, so that `bezel migrate` creates the tables.
- Run the worker beside the endpoint, in the web process
  (`Task.spawn { worker.run }` before `Bezel.start`, with
  `config.database_url`), or as a process of its own whose main is
  `Divider.serve(url, jobs: [...], queues: {...})`.
- In a controller, enqueue in the request's transaction
  (`conn.repo.transaction { |tx| ...; SendWelcome.enqueue(repo: tx, ...) }`)
  so that the job exists only if the request's work was saved.

## License

MIT No Attribution (LICENSE).
