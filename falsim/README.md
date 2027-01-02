# Falsim in the same tests

[Falsim](https://github.com/semistrict/falsim) is free, under the MIT licence, and does what badluck does: it runs a
program in a machine whose every run can be had again, runs it under other schedules of its threads, and names the step
that decides a failure. It does much more than that, see its README. So which of the two finds the failure of a flaky
test? Here both get the same tests, the same kind of machine, and one hour for each test.

badluck's hours are over. For the tests of other projects they are in [the blind test](../blind/README.md), for our own
example in [this run](https://github.com/skillmerc/badluck/actions/runs/52896004989). Falsim's hours were on
2 January 2027, in [this run](https://github.com/skillmerc/badluck/actions/runs/53271139109). The rules below and the
scripts beside this page were public before the first of them. After the first hours had begun, one part was added: both
tools got [a later hour](#a-later-hour-for-apache-pulsar) in one of the tests.

**In short:** in six tests both tools had their hour. badluck found the failure in four of them, and Falsim, with the
pauses it makes if you say nothing, in none. Then Falsim got ten more minutes with pauses of up to half a second. In two
of the four the failure now came, sooner and far more often than with badluck. So one setting decides a lot here. In the
last two tests neither tool found anything. [All the numbers](#what-the-hours-gave).

badluck is ours, so read this with care. We use Falsim the way its documentation says. If you know a better one, please
[open an issue](https://github.com/skillmerc/badluck/issues), and this page will say so.

## The rules, written down before the first hour

- Falsim is [v0.4.0](https://github.com/semistrict/falsim/releases/tag/v0.4.0) of 31 December 2026, the file
  `falsim-x86_64-linux.tar.gz` of its release with the sha256
  `c3d5860abdd9ec1f35651b8880ee1ef88f0967eac31bd54d0adefad180a1c58c`. [get.sh](get.sh) installs it.
- The tests are the ones that badluck hunted in, built by [the same recipes](../blind/cases), and SQLite 3.51.2 from
  [our examples](../examples/sqlite-wal-reset), which has a known bug. Each job prints a sum over all files of the built
  test. The jobs of the blind test printed it too, so anybody can see whether the files are the same.
- Each test of another project runs in the image in which it had passed without badluck, made as in
  [alone.sh](../blind/alone.sh). SQLite's runs in busybox, the image that badluck takes when a case names none. In all
  of them `point` does nothing. With it a case tells badluck that all is set up and the test is about to start.
- Each test gets one hour, once, on one of GitHub's free machines with 4 processors. `falsim check` then runs 4 machines
  at once, one for each processor, which is its default.
- The hour has two parts, both from Falsim's documentation. First what [its tutorial][tutorial] does: 64 schedules from
  the start of the program. Then, for the rest of the hour, as many schedules as there is time for
  [from a step][from a step] on. That is the step at which the case calls `point`, and badluck's futures start there
  too. For gbrain the two commands are

  ```sh
  falsim check --image falsim-gbrain --mem 2048 --all --no-narrow -- ./run
  falsim check --run RUN --schedule-from STEP --schedules 1000000 --all --no-narrow
  ```

  RUN is the test once with nothing disturbed, just before the hour begins, and STEP is where it calls `point`. That run
  and the making of the image do not count.

- Everything else is as Falsim has it if you say nothing, but for three settings. `--all` goes on after the first
  failure, because that one may have another message than the issue. `--no-narrow` leaves out the search for the
  deciding step, which would come off the hour. badluck's hour is without that search as well. `--mem` gives a test as
  much memory as it has with badluck, where that is more than Falsim's 1,024 MiB.
- Falsim has [two clocks](https://github.com/semistrict/falsim/blob/v0.4.0/docs/pmu.md) and tests itself which one a
  machine allows. On AMD we do before that what its documentation asks for. Each job prints which clock it was. On exit
  time, the one it takes where the processor shows no exact counter, computing takes no time.
- **Found** means what it means in the blind test: within the hour the test fails with the message of the issue, and
  this failure comes back 100 of 100 times. With Falsim that is `falsim replay`, each time with a machine that boots
  anew. It compares every event and every switch between threads with the recording. That asks more than the blind test
  asked of badluck, where each clone only had to fail with the message again. The first failure with the message
  decides, and its 100 replays take as long as they take. Up to two more are replayed after it if there is time: 15
  minutes later no replay starts any more, and then we say how many there were.
- Our own example has no issue. Every run of it that ends with exit status 1 counts, which is how its last check says
  that the books are wrong.
- Chatto's test had failed in badluck's machine by itself, so badluck had no hour in it. Falsim gets none either, only
  the first part, so that we can say whether it fails in there by itself too.
- Before the first hour each test lives once in Falsim's machine with nothing disturbed, and in 8 schedules. That is no
  hunt. If a test does not run in there, our scripts may be mended until the first hour starts. One that still does not
  run stays in the table as that. One that fails with nothing disturbed counts neither way, as in the blind test.
- If an hour finds nothing with the message of the issue, ten more minutes follow with `--stall-max 500ms`. They do not
  count, and what they give is said beside the table. The reason is below.
- If GitHub's machine is lost or cannot be set up, that hour starts again from the beginning. If its disk is full before
  the hour is over, a second try would fill it too, so the hour ends there and the table says when. If Falsim itself
  stops in the first part, the second still begins. If it stops in the second, the hour is over.
- From the first hour on nothing changes any more: not Falsim, not a test, not a script.

## Where the two are not alike

- **Where they can hold a task.** badluck at the addresses where tasks make system calls or touch memory that others can
  reach. Falsim where the program makes a system call, and nowhere else, as [its documentation][points] says. For a race
  with no system call inside, it has a line of its SDK to put into the program, and then it can switch there too. We
  change no test, so we do not use it. On a processor with an exact counter, [`--preempt`][preempt] can also interrupt a
  program that computes. It is off if you say nothing, and its documentation says to leave it off for a program that
  finishes without it, so we do.
- **How long they hold a task.** badluck up to a third of a test's own run time for one pause, by itself. Falsim's
  pauses are 1.28 ms at most, and [`--stall-max`][longer] makes them longer. Its documentation says when one needs that,
  and also that a search then finds less of what needs only a short pause. gbrain's test compares a measured time with a
  limit that is about 250 ms away, so with Falsim's default it can hardly fail. That is what the ten more minutes are
  for: with 500 ms one pause can be long enough.
- **Random numbers.** badluck gives every future its own, so what a program draws from the kernel, the order of a hash
  map for example, changes from try to try. Falsim's schedules keep those of the first run. [`--seeds`][seeds] would try
  others, but it is 1 if you say nothing, and we leave it.
- **How many processors a program sees.** One, in both. Falsim can say another number with `--cores`, badluck cannot, so
  we leave it. Java and Go are told 4 by the cases themselves, for both tools.
- **How badluck's numbers were made.** On 31 December 2026, and for row 8 on 2 January 2027, by commit `dd919ea`. Its
  hunt in SQLite's example had two machines for half an hour each, not one for an hour.

## A later hour, for Apache Pulsar

Written down on 2 January 2027, after the first hours had begun and before this one. It changes nothing in them.

Pulsar's test had not ended in Falsim's machine when we stopped it. Without a tool it took 1.4 to 2.5 seconds, 20 times
[before the blind test](https://github.com/skillmerc/badluck/actions/runs/52935450299). In Falsim's machine, with
nothing disturbed, it was still running after 15 minutes, so we stopped
[the look](https://github.com/skillmerc/badluck/actions/runs/53269002005). By the rules above that means no hour.

But our case has a part in it. It tells Java that there are 4 processors, and with 4 processors and 2 GB Java takes G1
as its garbage collector. We tried what that does, for two minutes at most, in jobs that are not public:

| What Java is told | The collector it takes | In Falsim's machine |
|---|---|---|
| 4 processors, by our case | G1 | still running after two minutes |
| 4 processors, by Falsim's `--cores 4` and not by our case | G1 | still running after two minutes |
| 1 processor | the serial one | passed |
| 4 processors, and to take the serial collector | the serial one | passed |

What holds it up with G1 we do not know. When the two minutes were over, the same thread of G1 was trying to get a lock
in both runs. Falsim said that the machine was still making exits, and [its documentation][hung] calls such a run slow,
not stuck. So the test may end there after a longer time. We did not wait longer than 15 minutes. A thread that waits
without yielding [keeps the one processor][limits]. That could have a part in it, but Falsim has another message for a
machine that is stuck in this way, and we did not get that one. `--preempt` is made for such a thread, but it needs an
exact counter of the processor, and the machines of GitHub on which we looked have none.

So both tools get one more hour in Pulsar's test, with one more setting for Java:

- It is `-XX:+UseSerialGC`, one more line in the `jvm.args` of the built case. [later.sh](later.sh) adds it and prints
  the difference. Java is still told 4 processors.
- badluck needs a new hour as well, because this is no longer the test of the blind test. It is the same badluck as
  there, with the same kernel and the same virtax. If it finds the failure, the 100 clones come in a job of their own,
  as there.
- Before its hour the test has to pass without a tool, at least 19 of 20 times, and then with each tool while nobody is
  paused. Where it does not, there is no hour.
- Everything else is as in the rules above and in those of [the blind test](../blind/README.md): one hour for each tool,
  once, and "found" means the same.
- We chose this collector because Falsim gets through the test with it. We have not hunted in this test yet, with either
  tool. In the tries above Falsim also ran 8 schedules of it, as in every look, and all passed. We do not know whether
  the failure of the issue can come at all without G1.
- The result will stand below in a row of its own, whatever it is. The row of Pulsar's test as it was will say that
  Falsim had no hour in it, and why.

## What the hours gave

"With the message" counts the runs that failed with the message of the issue, and in row 7 every run that ended with
exit status 1. The times count from the beginning of the hour, for badluck in row 7 from the beginning of each machine's
half hour, and in the last column from the beginning of the ten minutes. The last column is the ten minutes more, with
`--stall-max 500ms`, which do not count.

| | Test | badluck in its hour | Falsim in its hour | Falsim, ten minutes more with longer pauses |
|---|---|---|---|---|
| 1 | vLLM-Omni | 7,702 futures, none with the message | 1,144 schedules, none | 200 schedules, none |
| 2 | Apache Pulsar | 868 futures, 1 with the message, after 1,822 s, **found** | no hour, see below | not run |
| 3 | gbrain | 323 futures, 4 with the message, the first after 302 s, **found** | 832 schedules, none | **136 schedules, all 136 with the message, the first after 17 s** |
| 4 | Ardia | 9,374 futures, 22 with the message, the first after 361 s, **found** | 4,844 schedules, none | 584 schedules, none |
| 5 | Chatto | no hour, it fails by itself | no hour, it fails by itself | not run |
| 6 | Pydantic AI | 751 futures, none with the message | 844 schedules, none | 136 schedules, none |
| 7 | SQLite 3.51.2, our example | 24,863 futures on two machines, half an hour each, 6 with exit status 1, the first after 334 s on one and after 1,183 s on the other, **found** | 7,132 schedules, none | 672 schedules, none |
| 8 | Apache Pulsar with Java's serial collector, later | 1,272 futures, 1 with the message, after 1,595 s, **found** | 1,440 schedules, none | **236 schedules, 5 with the message, the first after 61 s** |

Rows 1 to 6 of badluck are from [the blind test](../blind/README.md#what-the-hour-gave), row 7 from [this
run](https://github.com/skillmerc/badluck/actions/runs/52896004989). Falsim's rows 1 and 3 to 7 are from [its
hours](https://github.com/skillmerc/badluck/actions/runs/53271139109), and row 8 is from [the later
hour](https://github.com/skillmerc/badluck/actions/runs/53276579169), for both tools.

- **Row 2.** With nothing disturbed the test had not ended after 15 minutes in Falsim's machine, so we stopped it. Our
  case has a part in that, [see above](#a-later-hour-for-apache-pulsar). Row 8 is the same test with another collector.
- **Rows 3 and 8, the longer pauses.** In gbrain's test a measured time is compared with a limit, so a pause that is
  long enough is all it takes. We expected that before the hour and wrote it down above. In Pulsar's test we did not
  expect it. Our script does not replay what it finds in these ten minutes, so we cannot say how often these failures
  come back.
- **Row 5.** In Falsim's machine Chatto's test fails with the message of the issue when nothing is disturbed, and it
  passed in all 64 schedules. In badluck's machine it had failed by itself too.
- **Row 8, badluck.** Two more futures failed, but with another end: Java stopped with exit status 134. They do not
  count, and we have not looked into them. The one with the message came back in 100 of 100 clones, and again in 100 of
  100 on another machine.
- **What Falsim found in an hour, it would have replayed 100 times.** There was nothing to replay.

**What this does not say**

- Each test had one hour, once. Where badluck found one failure in an hour, rows 2 and 8, the next hour could bring
  none.
- We chose the tests. Rows 1 to 6 were picked for badluck's blind test, and row 7 is our own example, with a bug that
  badluck was known to find. Nobody picked a test because Falsim does well in it.
- We know badluck better than Falsim. Somebody who knows Falsim well might have taken longer pauses from the start, or
  put a line of its SDK into the program.
- GitHub gives out its machines by chance. Only in vLLM-Omni's test did both tools have the same type of processor
  throughout. In Ardia's, Pydantic AI's and row 8's test badluck had a newer one. So the counts and times do not compare
  how fast the two are.
- It says nothing of what only Falsim does: several machines with a network, ARM, Macs, a debugger that goes backwards.

**If you use Falsim on a flaky test,** try `--stall-max` with more than its default too. That is what we take from rows
3 and 8.

**The clock** was exit time in all of Falsim's runs. Falsim says so in the logs ("recording with exit time"). Our own
line there says "unknown", because `falsim pmu status` may not read the counter on these machines. So we tried it apart,
in jobs that are not public, on GitHub's machines with the same types of processor, with that permission and as root.
They show no exact counter at all, and then Falsim takes exit time.

**The files** of gbrain's, Ardia's and Chatto's tests are the same as in the blind test to the byte, by the sums that
the jobs print, and so are Pulsar's before the one line added for row 8. For SQLite there is nothing to compare:
badluck's jobs printed no sum. The sums of vLLM-Omni and Pydantic AI differ between any two builds: when we built each
twice, only time stamps were different.

## Run it yourself

[`measure`](../.github/workflows/measure.yml) does it on GitHub's machines, first its part "falsim-look", then
"falsim-hunt". The later hour is its part "pulsar-serial", for both tools. On a Linux machine with KVM and Docker that
you can throw away, because the recipes install what they need, and with `falsim` on the path:

```sh
blind/build.sh gbrain built/gbrain   # Ardia has to be built on Ubuntu 24.04
falsim/image.sh built/gbrain
python3 falsim/hour.py hunt built/gbrain
```

For the later hour `falsim/later.sh built/pulsar later/pulsar` comes after the build, and `later/pulsar` is the case.

[tutorial]: https://github.com/semistrict/falsim/blob/v0.4.0/docs/tutorial-container.md#find-a-failing-interleaving
[from a step]: https://github.com/semistrict/falsim/blob/v0.4.0/docs/tutorial-advanced.md#count-the-schedules-that-fail-from-a-step
[longer]: https://github.com/semistrict/falsim/blob/v0.4.0/docs/design.md#longer-stalls
[preempt]: https://github.com/semistrict/falsim/blob/v0.4.0/docs/pmu.md#preempting-a-computing-thread
[points]: https://github.com/semistrict/falsim/blob/v0.4.0/docs/tutorial-points.md
[hung]: https://github.com/semistrict/falsim/blob/v0.4.0/docs/tutorial-advanced.md#find-where-a-run-hung
[limits]: https://github.com/semistrict/falsim/blob/v0.4.0/docs/design.md#limits
[seeds]: https://github.com/semistrict/falsim/blob/v0.4.0/docs/tutorial-advanced.md#try-other-seeds-from-a-step
