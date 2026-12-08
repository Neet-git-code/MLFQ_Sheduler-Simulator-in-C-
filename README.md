MLFQ CPU & I/O Scheduler Simulator

A tick-by-tick simulator of the Multi-Level Feedback Queue (MLFQ) CPU scheduler, written in C++17 for the Operating Systems course (CS310). FCFS and Round-Robin run on the same engine, so all three schedulers can be compared fairly on identical workloads.

Author: Neet Lahoti

Features
Four priority queues (Q0 highest) with quanta of 2, 4, 8 and 16 ms. Q3 behaves like Round-Robin.
The five MLFQ rules, including cumulative allowance accounting (Rule 4) and a periodic priority boost (Rule 5).
Processes alternate between CPU and I/O bursts and move through the New, Ready, Running, Blocked and Terminated states.
Preemption: a waiting process of higher priority takes the CPU from a lower-priority one.
FCFS and Round-Robin (4 ms) baselines on the same engine and process control blocks.
Four seeded workloads: CPU-bound, interactive, gaming and mixed.
Optional multi-core mode (1 to 64 cores) with one thread per core and a std::mutex protecting the shared queues and PCBs.
ASCII Gantt chart, per-process metrics table, live queue view, results.csv export and matplotlib charts.
Automated tests for starvation, response time, anti-gaming demotion, accounting consistency and multi-core determinism.
Requirements
g++ with C++17 support, and make
python3 with matplotlib (only for the charts)

On Ubuntu or WSL:

bash
sudo apt update
sudo apt install -y build-essential python3 python3-matplotlib
Build and run
bash
make            # builds ./scheduler and ./run_tests
make test       # runs the tests
./scheduler     # interactive menu
make plot       # runs the mixed workload and draws the charts

Without make:

bash
g++ -std=c++17 -O2 -Wall -Wextra -Wpedantic -pthread main.cpp mlfq_scheduler.cpp \
    baseline_schedulers.cpp workload_generator.cpp metrics_exporter.cpp -o scheduler
g++ -std=c++17 -O2 -Wall -Wextra -Wpedantic -pthread tests.cpp mlfq_scheduler.cpp \
    baseline_schedulers.cpp workload_generator.cpp metrics_exporter.cpp -o run_tests
Usage

With no arguments, ./scheduler shows a menu. Press Enter to accept the default shown in [ ].

Or use flags:

bash
./scheduler --workload mixed
./scheduler --workload gaming --mode mlfq
./scheduler --workload gaming --mode mlfq --no-antigaming
./scheduler --workload cpu --cores 4 --boost 50 --seed 7
./scheduler --mode mlfq --live
Option	Meaning	Default
--workload cpu|interactive|gaming|mixed	Type of processes	mixed
--mode compare|mlfq|fcfs|rr	Which scheduler(s) to run	compare
--cores N	Simulated CPU cores (1 to 64)	1
--boost MS	Priority boost interval S in ms (0 turns it off)	50
--seed N	Seed for the workload generator	42
--csv FILE	CSV output file	results.csv
--no-antigaming	Use naive per-dispatch accounting instead of Rule 4	off
--live	Print queue lengths and running processes every 20 ms	off

The same seed always produces the same processes, so results are repeatable.

The MLFQ rules
Rule	Behaviour
1 and 2	The highest non-empty queue runs first. Processes in the same queue take turns (Round-Robin).
3	Every new process starts in Q0.
4	CPU time used at a level is counted across dispatches and I/O. When the level's allowance is used up, the process moves down one queue, even if it gave up the CPU just before its quantum ended.
5	Every S ms, all ready and running processes return to Q0 with a fresh allowance.

A process that blocks for I/O keeps its queue level, and returns to the same queue when the I/O finishes.

Workloads
Workload	Processes	Behaviour
cpu	6 batch	CPU bursts of 30 to 60 ms, rare I/O
interactive	8 interactive	CPU bursts of 1 to 2 ms, I/O of 4 to 10 ms
gaming	2 batch, 3 gaming	Gaming jobs run 1.9 ms, then 1 ms of I/O, repeatedly, to test Rule 4
mixed	3 batch, 4 interactive, 2 gaming	All three together

Processes are named by type and PID, for example batch1, inter4 and game8.

How it works

Time advances in ticks of 0.1 ms (10 ticks = 1 ms), so a 1.9 ms burst is exactly 19 ticks. Every tick the engine:

moves processes whose I/O has finished from Blocked to Ready,
admits new arrivals,
applies the priority boost if it is due,
picks the next process for each core, preempting if a higher priority is waiting,
runs each running process for one tick,
handles the outcome: finished, blocked for I/O, or quantum used up.

The engine models the machine. A scheduling policy (FCFS, Round-Robin or MLFQ) only decides the order and the time slices.

Project layout
File	Role
pcb.hpp	Process control block, states and burst types
mlfq_scheduler.hpp/.cpp	The simulation engine and the MLFQ policy
baseline_schedulers.hpp/.cpp	FCFS and Round-Robin policies
workload_generator.hpp/.cpp	Seeded workload generation
metrics_exporter.hpp/.cpp	Gantt chart, tables, summaries and CSV export
main.cpp	Menu and command-line interface
tests.cpp	Behavioural tests
plot_results.py	Bar charts from results.csv
Makefile	Build, test and plot targets
Metrics
Metric	Definition
Response time	First time on the CPU minus arrival time
Turnaround time (TAT)	Completion time minus arrival time
Waiting time	Total time spent Ready
MaxGap	Longest single wait in the Ready state (starvation indicator)
WakeLat	Average wait for the CPU after an I/O completes
CS	Number of context switches
Example

Process A arrives at 0 ms and needs 10 ms of CPU. Process B arrives at 3 ms with 1 ms of CPU, 4 ms of I/O, then 1 ms of CPU. Under MLFQ (1 ms per column):

CPU0 |AAABAAAABAAA|
A    |001.1112.222|    digit = queue it ran in, . = ready
B    |   0iiii0   |    i = waiting for I/O

A is demoted Q0, Q1, Q2. B preempts A when it arrives and again when its I/O finishes, so B's response time is 0 ms. Under FCFS, B would wait 7 ms.

Results

Mixed workload, 1 core, S = 50 ms, seed 42 (averages over all processes, in ms):

	FCFS	RR	MLFQ
Response time	79.0	9.8	1.4
Response time, interactive jobs	94.7	12.8	2.7
Turnaround time	276.2	306.2	293.8
Waiting time	186.1	216.1	203.7
Context switches	122	168	245

Other measurements from the tests and runs:

Starvation: with a stream of short jobs arriving, one long job's longest wait is 400 ms without the boost and 52 ms with it.
Gaming: in the gaming workload, those jobs' average turnaround time is 190.8 ms with naive accounting and 337.5 ms with Rule 4.

MLFQ gives much faster response without knowing job lengths in advance. It does so at the cost of more context switches, and it does not minimise average turnaround time.

Tests

make test runs five checks:

No starvation: with the boost on, a long job's wait stays bounded, and every job finishes under heavy CPU load.
Interactive response: across five seeds, interactive jobs have much lower response time under MLFQ than under FCFS and RR.
Anti-gaming: gaming jobs reach Q3 with Rule 4, and are never demoted with the naive rule.
Accounting: for every scheduler, workload and core count, turnaround equals waiting plus CPU plus I/O time, busy time equals total CPU work, and no process runs on two cores in one tick.
Determinism: the same 4-core run gives the same schedule every time.

The tests also pass under AddressSanitizer, UndefinedBehaviorSanitizer and ThreadSanitizer.

Design decisions and limitations
A preempted process goes to the front of its queue and keeps the allowance it has already used.
The boost affects Ready and Running processes. Blocked processes keep their level.
Context switches are counted but take no simulated time.
All cores share one set of queues. Each core has a thread, but one mutex serialises the work, so this models synchronisation and gives no real speed-up.
The workloads are synthetic.
The wake-up wait after I/O is not always lower under MLFQ than under FCFS. With seed 7 on the mixed workload it is slightly higher, because interactive jobs can be demoted until the next boost.
References
R. Arpaci-Dusseau and A. Arpaci-Dusseau, Operating Systems: Three Easy Pieces, chapter "Scheduling: The Multi-Level Feedback Queue".
