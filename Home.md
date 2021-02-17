* Karate is an open-source API test automation tool.
* API tests are written using Behaviour Driven Development (BDD) Gherkin syntax
* There's no need to write step definition file as that's already embeded in the Karate Framework.
* Just Prepare the feature file & then run using Karate runner file.
* We can write java script/java methods to manipulate data

## Maven Dependencies
<pre>
&lt;dependency&gt;
    &lt;groupId&gt;com.intuit.karate&lt;/groupId&gt;
    &lt;artifactId&gt;karate-apache&lt;/artifactId&gt;
    &lt;version&gt;0.9.5&lt;/version&gt;
    &lt;scope&gt;test&lt;/scope&gt;
&lt;/dependency&gt;

&lt;!-- https://mvnrepository.com/artifact/com.intuit.karate/karate-junit4 --&gt;
&lt;dependency&gt;
    &lt;groupId&gt;com.intuit.karate&lt;/groupId&gt;
    &lt;artifactId&gt;karate-junit4&lt;/artifactId&gt;
    &lt;version&gt;0.9.5&lt;/version&gt;
    &lt;scope&gt;test&lt;/scope&gt;
&lt;/dependency&gt;
</pre>
