# Conceptual Design

The following figure shows the suggested conceptual database design of task apps. An example SQL-DDL script for creating the tables is provided in the [JavaDoc](https://etutor-plus-plus.github.io/task-app-starter/at/jku/dke/etutor/task_app/data/entities/package-summary.html) of the `at.jku.dke.etutor.task_app.data.entities` package.

![Conceptual Design](https://github.com/eTutor-plus-plus/task-app-starter/assets/13385585/bee679a6-65df-4439-8c44-fe0bb7541932)

# Entities

The following figure shows the interfaces and classes of the data model. Developers can either use the interfaces or the base-classes to create their own classes for task groups, tasks and submissions. If a task-app uses Jakarta Persistence API (JPA) for persisting the data, it is recommended to use the base-classes, as these are already configured with JPA-annotations.  Tasks belonging to a task group should implement `TaskInGroup` or extend `BaseTaskInGroup`.

![Starter Library: Data Classes and Interfaces](https://github.com/eTutor-plus-plus/task-app-starter/assets/13385585/a44909c7-3cea-4e5e-bb23-68ec14600664)

# Repositories

For task-apps using Spring Boot JPA for accessing data, the library provides interfaces in the `at.jku.dke.etutor.task_app.data.repositories` package. Task-apps must create interfaces that extend this interfaces and specify the implementations of the data model classes/interfaces (TaskGroup, Task, Submission).

![Starter Library: Repositories](https://github.com/eTutor-plus-plus/task-app-starter/assets/13385585/f71cb5f5-8d7f-4283-8863-7afa98bd9516)

