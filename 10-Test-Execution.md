## Junit Runner
Create a `JunitRunner` file in the same folder where the feature file is and then run the java file, it will execute the feature file.
* Feature file is under the package src\test\java --> tests.basic
* Runner file is under the same package src\test\java --> tests.basic
<pre>
package tests.basic;
import org.junit.runner.RunWith;
import com.intuit.karate.junit4.Karate;

@RunWith(Karate.class)
public class BasicTestRunner {

}
</pre>

## Maven Test
We can execute the test suites or single feature file using maven test. 
* Before executing the command. clean up target folder using the command `mvn clean`
* To run the tests use command `mvn test`
* In the Runner file, we can mention feature file and tags to filter out 
<br>`@KarateOptions(features = "classpath:animals/cats", tags = "~@ignore")`

## Command Line
* mvn test -DargLine="-Dkarate.env=qa" 
* mvn test -DargLine="-Dkarate.env=qa" "-Dkarate.options=--tags @Regression"
* mvn test "-Dkarate.options=--tags ~@ignore classpath:demo/cats/cats.feature" -Dtest=DemoTestParallel

