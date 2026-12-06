# Computer Networks

Homework for the "Computer Networks" course.

| Module | Topic                                    | File                                                                           |
| ------ | ---------------------------------------- | ------------------------------------------------------------------------------ |
| 1      | Fundamentals of computer networks        | [homework/module1/imanov_homework_1.md](homework/module1/imanov_homework_1.md) |
| 2      | Transport layer and network services     | [homework/module2/imanov_homework_2.md](homework/module2/imanov_homework_2.md) |
| 3      | Web protocols and the application layer  | [homework/module3/imanov_homework_3.md](homework/module3/imanov_homework_3.md) |
| 4      | Infrastructure and networking in DevOps  | [homework/module4/imanov_homework_4.md](homework/module4/imanov_homework_4.md) |
| 5      | Network diagnostics and security         | [homework/module5/imanov_homework_5.md](homework/module5/imanov_homework_5.md) |

The answer files are written in Ukrainian, as the assignments require.

Modules 1–3: all commands were run in the terminal of an Ubuntu 24.04 Docker
container.

Module 4: the commands were run on an isolated lab host, an Alpine Linux
container running its own Docker Engine (Docker-in-Docker), so that routing,
`iptables` rules and port publishing could be examined on a separate machine.

Module 5: `tcpdump` and `curl` ran in an Ubuntu 24.04 Docker container, and the
reverse proxy demonstration used an `nginx` container.

`homework/module3/test_api.py` is the small local REST API used in module 3 to
demonstrate HTTP methods.
