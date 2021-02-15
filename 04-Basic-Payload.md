If we want to POST data then follow this approach

## BasicPayload.feature

<pre>Feature: Basic Payload Test
  
  Background:
      * def jsonPayload = read('./data/data.json')
      * url 'https://reqres.in/api/users'

  Scenario: Create user details
    Given request jsonPayload
    And header Content-Type = 'application/json'
    When method POST
    Then status=201
    And print response
</pre>

## data.json
src\test\java\data\data.json

<pre>
{
	"data": {
		"last_name": "Weaver",
		"id": 2,
		"avatar": "https://reqres.in/img/faces/2-image.jpg",
		"first_name": "Janet",
		"email": "janet.weaver@reqres.in"
	},
	"support": {
		"text": "To keep ReqRes free, contributions towards server costs are appreciated!",
		"url": "https://reqres.in/#support-heading"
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