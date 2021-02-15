In this section we will look into it three things
* Parallel Run
* Cucumber Reporting
* Logging

## Add dependency for cucumber reporting
Add below maven dependency in `pom.xml` file
<pre>
&lt;!-- https://mvnrepository.com/artifact/net.masterthought/cucumber-reporting --&gt;
&lt;dependency&gt;
    &lt;groupId&gt;net.masterthought&lt;/groupId&gt;
    &lt;artifactId&gt;cucumber-reporting&lt;/artifactId&gt;
    &lt;version&gt;4.4.0&lt;/version&gt;
&lt;/dependency&gt;
</pre>

## Add commons-io dependency for file copying
Add below maven dependency in `pom.xml` file
<pre>
&lt;!-- https://mvnrepository.com/artifact/commons-io/commons-io --&gt;
&lt;dependency&gt;
    &lt;groupId&gt;commons-io&lt;/groupId&gt;
    &lt;artifactId&gt;commons-io&lt;/artifactId&gt;
    &lt;version&gt;2.6&lt;/version&gt;
&lt;/dependency&gt;
</pre>

## Add logging configuration
Add `logback-test.xml` under `src\test\java`
<pre>
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;configuration&gt;
 
    &lt;appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender"&gt;
        &lt;encoder&gt;
            &lt;pattern&gt;%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n&lt;/pattern&gt;
        &lt;/encoder&gt;
    &lt;/appender&gt;
  
    &lt;appender name="FILE" class="ch.qos.logback.core.FileAppender"&gt;
        &lt;file&gt;target/karate.log&lt;/file&gt;
        &lt;encoder&gt;
            &lt;pattern&gt;%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n&lt;/pattern&gt;
        &lt;/encoder&gt;
    &lt;/appender&gt;    
   
    &lt;logger name="com.intuit.karate" level="DEBUG"/&gt;
   
    &lt;root level="info"&gt;
         &lt;!-- &lt;appender-ref ref="STDOUT" /&gt; --&gt;
        &lt;appender-ref ref="FILE" /&gt;
    &lt;/root&gt;
  
&lt;/configuration&gt;
</pre>

## Create BasicFeature1.feature
<pre>
Feature: User details
  
  Background:
      * url 'https://reqres.in'

  Scenario: Get call test
    Given path '/api/users/2'
    When method GET
    Then status=200
    Then print response
</pre>

## Create BasicFeature2.feature
<pre>
Feature: User details
  
  Background:
      * url 'https://reqres.in'

  Scenario: Get call test
    Given path '/api/users/3'
    When method GET
    Then status=200
    Then print response
</pre>

## Create Test Runner (ParallelTestRunner.java) 
<pre>
package testscripts.parallel;
import static org.junit.Assert.assertTrue;
import java.io.File;
import java.util.ArrayList;
import java.util.Collection;
import java.util.List;

import org.apache.commons.io.FileUtils;
import org.junit.Test;
import com.intuit.karate.Results;
import com.intuit.karate.Runner;
import net.masterthought.cucumber.Configuration;
import net.masterthought.cucumber.ReportBuilder;


// important: do not use @RunWith(Karate.class)
public class ParallelTestRunner {

    
    @Test
    public void testParallel() {
        //System.setProperty("karate.env", "demo"); // we are not using this so commented out
        //Results results = Runner.path("classpath:demo").tags("~@ignore").parallel(5);   
        Results results = Runner.parallel(getClass(),5);   //use either this line or the above line
        generateReport(results.getReportDir());
        assertTrue(results.getErrorMessages(), results.getFailCount() == 0);        
    }
    
    public static void generateReport(String karateOutputPath) {        
        Collection<File> jsonFiles = FileUtils.listFiles(new File(karateOutputPath), new String[] {"json"}, true);
        List<String> jsonPaths = new ArrayList(jsonFiles.size());
        jsonFiles.forEach(file -> jsonPaths.add(file.getAbsolutePath()));
        Configuration config = new Configuration(new File("target"), "demo");
        ReportBuilder reportBuilder = new ReportBuilder(jsonPaths, config);
        reportBuilder.generateReports();        
    }
}
</pre>

## Execute Test
* Run the `ParallelTestRunner.java `
* It will create reports at `\target\cucumber-html-reports\overview-features.html`
* The karate log will be available at `\target\karate.log`
* I have intentionally commented out `appender-ref ref="STDOUT"` so that it doesn't print all the run time information in console.
* Lets say we have two scenarios in a feature file and we want to run only one scenario in parallel then add the tag `@parallel=false` above the scenario that we don't want to run in parallel. The feature files will still run in parallel only this scenario will run in sequential. 
* If we want to delay the execution to test if the scenarios are running in parallel then use the step `* call sleep 10` and it will add ten seconds.

## Generate only Cucumber Report
Above we see its running in parallel and generating the cucumber report. If we want to generate only the cucumber report and don't bother about parallel run then simply use the below code in the method testParallel()

<pre>
 @Test
    public void testParallel() {
        generateReport("target/surefire-reports");
    }
</pre>

## Exclude Feature/Scenario
You can exclude feature files/scenarios by applying `@ignore` tag.
<br><br>Feature File
<pre>
@ignore
Feature: User details
  
  Background:
      * url 'https://reqres.in'

  Scenario: Get call test
    Given path '/api/users/2'
    When method GET
    Then status=200
    Then print response
    * call sleep 10
</pre>
Runner File
<pre>
@KarateOptions(tags = "~@ignore") 
public class TestRunner {

}
</pre>

## Reference
* Karate Parallel run demo - https://github.com/intuit/karate/blob/master/karate-demo/src/test/java/demo/DemoTestParallel.java
* Karate log - https://github.com/intuit/karate check section `Logging`