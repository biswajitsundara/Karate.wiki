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