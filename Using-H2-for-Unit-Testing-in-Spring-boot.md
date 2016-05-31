If you are using a real database in Spring Boot, then that database should be always available, even when running tests, which makes your tests not portable. The solution is to use an embedded DB for testing to cut the dependency on a real DB.

To configure Spring Boot with H2:

You add the H2 driver dependency to your POM:

	<dependency>
		<groupId>com.h2database</groupId>
		<artifactId>h2</artifactId>
		<scope>test</scope>
	</dependency>


Create a new application properties file denoted `application-test.properties` with the following content:

	spring.datasource.url = jdbc:h2:~/testdb;DB_CLOSE_ON_EXIT=FALSE
	spring.datasource.username = sa
	spring.datasource.password = 
	spring.datasource.driverClassName = org.h2.Driver

Note: This mechanism is intrinsic to Spring Boot, called Spring Profiles. You could have as many application properties files you wish following the nomenclature "application-{profileName}.properties" then you could reference them through the following annotation.


Then add the following annotation to your test classes:

`@ActiveProfiles("test")`

That's it, after that when you run your tests they will use the H2 database instead of seeking to connect the real DB.


To seed a database for testing you need to create two scripts one to populate the tables and another to empty them. For that matter we create the two SQL scripts `seed.sql` with `INSERT` statements and `purge.sql` with `DELETE` statements, we put them in the test resources build path, and then reference them with the following annotations on test classes:

	@SqlGroup({ 
		@Sql(executionPhase = ExecutionPhase.BEFORE_TEST_METHOD, scripts = "classpath:database/seed.sql"),
		@Sql(executionPhase = ExecutionPhase.AFTER_TEST_METHOD, scripts = "classpath:database/purge.sql") })

Then in the body of the class you autowire your DAO bean, and use it to fetch data and assert on its result.