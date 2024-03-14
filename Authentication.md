Task-apps may require authentication using API-keys. If an API-key is configured in the task administration, the key will be sent in the `X-API-KEY` header.

The starter provides classes for this type of authentication. The allowed API-keys (and their roles) are read from the application configuration. In order to activate the authentication functionality, create a class that extends `at.jku.dke.etutor.task_app.config.BaseSecurityConfig` and annotate it with `@Configuration`.
