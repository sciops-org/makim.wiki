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

1. **Pipeline Definition:** Extend Makim configuration file (YAML format) to
   include a dedicated section for defining pipelines. Pipelines will consist of
   a sequence of steps, where each step can be associated with any existing
   Makim target.

2. **Pipeline Execution:** Implement a pipeline execution mechanism within
   Makim, allowing users to run defined pipelines using a simple command-line
   interface. Pipelines should support both linear and branching flows, enabling
   complex task orchestration.

3. **Pipeline Visualization:** Integrate a graph visualization tool, such as
   `asciinet`, to allow users to view the structure and dependencies of defined
   pipelines. This feature will enhance transparency and aid in debugging
   complex workflows.

4. **Documentation:** Update Makim's documentation to include comprehensive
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

---

## Project Idea 2: Adding Windows Support for Makim

### Abstract

Makim is a powerful and versatile automation tool used widely in software development for task orchestration and workflow management. However, one significant limitation has been its lack of native support for Windows, a platform frequently used by developers. This project proposal aims to bridge this gap by enhancing Makim's compatibility with Windows environments.

Currently, Makim relies on the `sh` library, which is not fully compatible with Windows. The proposed project seeks to abstract the usage of `sh` within Makim and introduce an alternative approach that seamlessly integrates with Windows systems. Two promising alternatives, `subprocess` and `plumbum`, will be explored for this purpose.

The primary objectives of this project are as follows:

1. **Windows Compatibility:** Implement a platform detection mechanism within Makim to identify when it's running on Windows. When running on Windows, the tool should automatically switch to using the Windows-compatible alternative (e.g., `subprocess` or `plumbum`) for executing commands.

2. **Testing and Evaluation:** Thoroughly test the compatibility and performance of the chosen alternative(s) on both Windows and Unix-like systems. Benchmarking will be conducted to determine if the alternative(s) offer advantages over the current `sh` implementation.

3. **Documentation:** Update Makim's documentation to reflect the new Windows compatibility features and provide clear guidelines for users on how to utilize the tool effectively on Windows platforms.

4. **Community Engagement:** Encourage community involvement by seeking feedback and contributions from users and developers, especially those working in Windows-centric environments. Create blog posts.

This project presents an exciting opportunity to make Makim more accessible to a broader audience of developers, including those working in Windows-based environments. By addressing this limitation, we aim to enhance the usability and adoption of Makim, further solidifying its position as a valuable automation tool in the software development ecosystem.

### Current State

Current, Makim doesn't support windows, because it relays on the library `sh` that doesn't work on windows.

### Tasks

* https://github.com/osl-incubator/makim/issues/47

### Expected Outcomes

* The project should be able to be installed on Windows.
* Ability to be used with powershell as a backend
* The packaging recipe on conda-forge should be updated
* The creation of a blog post about new support
* Documentation should be updated
* The test on CI for windows should be enabled and any issues should be fixed

### Details

* Prerequisites:
  * Python
  * Object-oriented programming (OOP)
  * YAML
  * shell script
* Expected Time: 350 hours
* Potential Mentor(s): Ivan Ogasawara, Abhijeet

### References

* https://sh.readthedocs.io/en/latest/
* https://pypi.org/project/plumbum/
* https://docs.python.org/3/library/subprocess.html

NOTE: Maybe pbs could be used as a reference. It is very old and it cannot be used directly, also the package on pypi doesn't look to be the same lib as the one on github (don't install it!).

* https://stackoverflow.com/a/46471030
* https://github.com/dbarnett/pbs