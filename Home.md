## Welcome to the Farray wiki!
**Farray** stands for **F**illable **Array** - an array with the `fill(v)` method,<br />
which sets all the values in the array to v.<br />
In this project, this method is O(1) time, and the array needs only 1 extra bit of space.<br />

This project is the implementation of the [In-Place Initializable Arrays](https://arxiv.org/abs/1709.08900) paper, written by Takashi Katoh & Keisuke Goto.

We chose C++ for its *templates* and easy *manipulation of memory*, <br />
and header-only to make it simple for existing projects to include it.

The wiki features:
* [Short explanation of the papaer and implementation](temppp)
* [Implementation skeleton and project overview](temppp)
* [Algorithmic time and space statistics](temppp)
* [Advanced Features](temppp)

The project is massively stress-tested, by the .cpp test files in the `tests` directory.

Enjoy!