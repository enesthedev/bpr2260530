<p align="center">
  <img src=".github/assets/logo.svg" alt="BPR2260530 logo" width="160">
</p>

<h1 align="center">BPR2260530</h1>

<p align="center">
  Exercise contents for the Software Development Environment and Tools lecture.
</p>

<p align="center">
  <a href="#exercises">Exercises</a> ·
  <a href="#running-an-exercise">Running an exercise</a>
</p>

This repository holds the exercises of the BPR2260530 Software Development Environment and Tools lecture from the Computer Programming department of Medipol University. Each exercise lives on its own branch.

## Exercises

| Exercise | Branch | Content |
|---|---|---|
| F1 | [`f1`](https://github.com/enesthedev/bpr2260530/tree/f1) | Maven multi-module project: a parent `pom.xml` with the `MavenModule1` and `MavenModule2` modules (Java 11) |

## Running an exercise

Requires a JDK (11 or newer) and Maven.

```bash
git clone https://github.com/enesthedev/bpr2260530.git
cd bpr2260530
git checkout f1
mvn package
```
