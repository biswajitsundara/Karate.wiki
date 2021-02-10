If we want to check for multiple records then use the below approach

## MultipleRecords.feature
<pre>
Feature: Check multiple records from response
  
  Background:
      * url 'https://reqres.in'
      * def expectedoutput = read('./data/mulrecords.json')
  
  
    Scenario Outline: Get call test for multiple records
    Given path '/api/users/' + &lt;path&gt;
    When method GET
    Then status=200
    And match response == expectedoutput[&lt;record&gt;]
    
    Examples:
    | path  | record | 
    | 2     | 0      | 
    | 3     | 1      | 
</pre>

## MulRecords.json
src\test\java\data\mulrecords.json

<pre>[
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
},

{
  "ad": {
    "company": "StatusCode Weekly",
    "text": "A weekly newsletter focusing on software development, infrastructure, the server, performance, and the stack end of things.",
    "url": "http://statuscode.org/"
  },
  "data": {
    "last_name": "Wong",
    "id": 3,
    "avatar": "https://s3.amazonaws.com/uifaces/faces/twitter/olegpogodaev/128.jpg",
    "first_name": "Emma",
    "email": "emma.wong@reqres.in"
  }
}
]
</pre>
## MultipleRecordTestRunner.java
<pre>import org.junit.runner.RunWith;
import com.intuit.karate.junit4.Karate;

@RunWith(Karate.class)
public class MultipleRecordTestRunner {

}
</pre>