# Philosophers

A multithreaded simulation of the dining philosophers problem in C, built as part of the 42 curriculum at 1337.

Each philosopher is a thread and each fork is a mutex. Philosophers eat, sleep and think, while a monitor thread stops the simulation when one of them dies of hunger or when everyone has eaten enough.

## Build

```sh
make
```

## Usage

```sh
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [meals_per_philosopher]
```

Times are in milliseconds. The program accepts 1 to 200 philosophers.

| Command | Expected result |
| --- | --- |
| `./philo 5 800 200 200 3` | Stops once every philosopher has eaten 3 times |
| `./philo 4 310 200 100` | One philosopher dies |
| `./philo 1 400 200 200` | The philosopher takes one fork and dies |

## Concepts

- POSIX threads (`pthread`)
- Mutexes protecting forks, meal data, the death flag and output
- Avoiding data races and deadlocks
