## ValidateResponse.feature

<pre>Feature: Validate user response
  
  Scenario: Validate user response
    * url 'https://reqres.in'
    * def expectedoutput = read('./data/data.json')
    
    Given path '/api/users/2'
    When method GET
    Then status=200
    And match response == expectedoutput
    And match response.data.id == 2
    And match response.data.last_name != null
    * def job_code = response.data.job_code
    And match job_code == null

</pre>

## data.json
<pre>
{
  "ad": {
    "company": "StatusCode Weekly",
    "text": "A weekly newsletter focusing on software development, infrastructure, the server, performance, and the stack end of things.",
    "url": "http://statuscode.org/"
  },
  "data": {
    "last_name": "Weaver",
    "id": 2,
    "avatar": "https://s3.amazonaws.com/uifaces/faces/twitter/josephstein/128.jpg",
    "first_name": "Janet",
    "email": "janet.weaver@reqres.in"
  }
}
</pre>

## ValidateTestRunner.java
<pre>
import org.junit.runner.RunWith;
import com.intuit.karate.junit4.Karate;

@RunWith(Karate.class)
public class ValidateTestRunner {

}
</pre>