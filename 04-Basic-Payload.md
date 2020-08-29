If we want to POST data then follow this approach

## BasicPayload.feature

<pre>Feature: Basic Payload Test
  
  Background:
      * def jsonPayload = read('./data/request.json')
      * url 'https://reqres.in/api/users'

  Scenario: Create user details
    Given request jsonPayload
    When method POST
    Then status=201
    And print response
</pre>

## data.json
src\test\java\data\data.json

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

## BasicPayloadTestRunner.java
<pre>import org.junit.runner.RunWith;
import com.intuit.karate.junit4.Karate;
@RunWith(Karate.class)
public class BasicPayLoadTest {

}
</pre>