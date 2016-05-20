If you are using a real database in Spring Boot, then that database should be always available, even when running tests, which makes your tests not portable. The solution is to use an embedded DB for testing to cut the dependency on a real DB.

To configure Spring Boot with H2:

You add the H2 driver dependency to your POM:

`<dependency>`

	`<groupId>com.h2database</groupId>`

	`<artifactId>h2</artifactId>`

	`<scope>test</scope>`

`</dependency>`


Create a new application properties file denoted "application-test.properties" with the following content:

`spring.datasource.url = jdbc:h2:~/testdb;DB_CLOSE_ON_EXIT=FALSE`

`spring.datasource.username = sa`

`spring.datasource.password = `

`spring.datasource.driverClassName = org.h2.Driver`

Note: This mechanism is intrinsic to Spring Boot, called Spring Profiles. You could have as many application properties files you wish following the nomenclature "application-{profileName}.properties" then you could reference them through the following annotation.


Then add the following annotation to your test classes:

`@ActiveProfiles("test")`

That's it, after that when you run your tests they will use the H2 database instead of seeking to connect the real DB.