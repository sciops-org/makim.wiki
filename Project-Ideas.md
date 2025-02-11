# Makim

- **Documentation**: https://osl-incubator.github.io/makim
- **License**: BSD 3 Clause: https://github.com/osl-incubator/makim/blob/main/LICENSE
- **Code of Conduct**: https://github.com/osl-incubator/makim/blob/main/CODE_OF_CONDUCT.md

---

## Project Idea 1: Adding Pipeline Support

### Abstract

Makim is a versatile and extensible automation tool designed to simplify complex
workflows and tasks in software development. While it excels at managing
individual targets, it currently lacks native support for defining and executing
pipelines, a critical feature for orchestrating sequences of tasks efficiently.
This proposal aims to extend Makim's capabilities by introducing support for
defining, running, and visualizing pipelines within Makim configuration files.

The core objectives of this project are as follows:

1. **Change from dependencies to hooks:** Instead of dependencies that just
   define pre-run targets, hooks would allow pre-run (setup) and post-run
   (teardown).

2. **Pipeline Definition:** Extend Makim configuration file (YAML format) to
   include a dedicated section for defining pipelines. Pipelines will consist of
   a sequence of steps, where each step can be associated with any existing
   Makim target.

3. **Pipeline Execution:** Implement a pipeline execution mechanism within
   Makim, allowing users to run defined pipelines using a simple command-line
   interface. Pipelines should support both linear and branching flows, enabling
   complex task orchestration.

4. **Pipeline Visualization:** Integrate a graph visualization tool, such as
   `asciinet`, to allow users to view the structure and dependencies of defined
   pipelines. This feature will enhance transparency and aid in debugging
   complex workflows.

5. **Documentation:** Update Makim's documentation to include comprehensive
   guidance on defining and executing pipelines. Provide examples and best
   practices for creating efficient and maintainable pipeline configurations.

### Current State

Currently, Makim has support for tasks, scheduled tasks, hooks, task dependencies, etc

### Tasks

- https://github.com/osl-incubator/makim/issues/26

### Expected Outcomes

- Support for pipelines
  - `makim pipeline run`
  - `makim pipeline show`
- Updates to the following files:
  - src/makim/cli/`__init__.py`
  - src/makim/schema.json
  - src/makim/core.py
- Creation of a new files:
  - src/makim/cli/pipelines.py (ref: src/makim/cli/cron_handlers.py)
  - src/makim/pipelines.py (ref: src/makim/scheduler.py)
- Comprehensive documentation and tests for all new commands.
- Blog post about Makim pipelines

### Details

- Prerequisites:
  - Hard Skills:
    - Python (intermediate to advanced level)
    - Command-line interface development (basic level)
    - JSON schema understanding
    - Basic concepts about pipelines between commands
  - Soft Skills:
    - Problem-solving
    - Code documentation
    - Collaboration through GitHub
- Expected Time: 350 hours
- Complexity: Medium
- Potential Mentor(s): Ivan Ogasawara, Abhijeet Saroha, Sandro Loch, Anavelyz Perez, Yurely Camacho

### References

- https://www.gnu.org/software/bash/manual/html_node/Pipelines.html
- https://airflow.apache.org/docs/apache-airflow/stable/index.html
