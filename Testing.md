A Spring Data Neo4j configuration was written for unit tests in order to use an embedded instance of Neo4j. This approach revokes dependency from an external Neo4j service and reduces run time to the extent that calls to the database are made internally rather than to another process.

Unit tests verify the functionality of the repository classes.

More details can be found on [CircleCI](https://circleci.com/gh/samuelrey/MovieMe).