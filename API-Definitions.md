<ul>
      <li>Rule Sets:
<ul>
      <li><a href="#rule">Get Rule as JSON</a>
      <li><a href="#rule-set">Get RuleSet as JSON</a>
      <li><a href="#rule-set-styles">Get RuleSet's styles as JSON</a>
      <li><a href="#user-content-math-maps">Get Math Maps as JSON</a>
      <li><a href="#user-content-math-map-categories">Get Math Map's Categories as JSON</a>
      <li><a href="#user-content-math-map-category-rules">Get Math Map Category's Rules as JSON</a> 
      <li><a href="#create-mapping">Create Mapping</a>
      <li><a href="#update-mapping">Update Mapping</a>
      <li><a href="#rule-mappings">Get a list of Mappings for the given Rule as JSON</a>
      <li><a href="#mappings">Get a list of all Mappings as JSON</a>
      <li><a href="#rulesets">Get a list of all RuleSets as JSON</a>
      <li><a href="#rules">Get a list of all Rules as JSON</a>
      
</ul>
</li>
<li>Speech Rule Engine:
<ul>
<li><a href="#user-content-export-rulesets">Export Rule Sets</a>      
<li><a href="#speech">Convert MathML To Text Description</a></li>
      
</ul>
</li>
<li>Reference Data:
<ul>
<li><a href="#countries">Get a list of all Countries as JSON</a>
      <li><a href="#states">Get a list of all States as JSON</a>
</ul>
</li>
</ul>

<h3 id="rule">Rule</h3>
<p>This endpoint retrieves a rule by id.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">GET http://localhost:1337/rule/{id}</code>
</p>

<h4>Query Parameters</h4>
<table class="table table-bordered">
    <thead>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required?</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>id</td>
            <td>Id of rule</td>
            <td>Yes</td>
        </tr>
    </tbody>
</table>

<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    <code>
        {
          "mappings": [
            {
              "createdAt": "2015-06-03T18:56:11.419Z",
              "rule": "556f4dbecc567ef81b8b29e7",
              "ruleSet": "556f4dbecc567ef81b8b29d5",
              "speak": "prescription take",
              "style": "default",
              "updatedAt": "2015-06-03T18:56:15.487Z",
              "id": "556f4dcbcc567ef81b8b45bb"
            }
          ],
          "mathMapCategory": "556f4dbecc567ef81b8b29de",
          "category": "So",
          "key": "211E",
          "names": null,
          "createdAt": "2015-06-03T18:55:58.354Z",
          "updatedAt": "2015-06-03T18:55:58.354Z",
          "id": "556f4dbecc567ef81b8b29e7"
        }
    </code>
</pre>

<h3 id="rule-set">Rule Set</h3>
<p>This endpoint retrieves a rule set by id.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">GET http://localhost:1337/ruleset/{id}</code>
</p>

<h4>Query Parameters</h4>
<table class="table table-bordered">
    <thead>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required?</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>id</td>
            <td>Id of rule set</td>
            <td>Yes</td>
        </tr>
    </tbody>
</table>

<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    <code>
        {
          "name": "mathspeak",
          "status": "Live",
          "permission": "Public",
          "createdAt": "2015-06-10T14:01:35.498Z",
          "updatedAt": "2015-06-10T14:01:35.498Z",
          "id": "5578433f6eb5d2ba1bfe3143"
        }
    </code>
</pre>

<h3 id="rule-set">Rule Set Styles</h3>
<p>This endpoint retrieves a rule set's styles by id.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">GET http://localhost:1337/ruleset/styles/{id}</code>
</p>

<h4>Query Parameters</h4>
<table class="table table-bordered">
    <thead>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required?</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>id</td>
            <td>Id of rule set</td>
            <td>Yes</td>
        </tr>
    </tbody>
</table>

<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    <code>
        [
          "default",
          "sbrief",
          "brief"
        ]
    </code>
</pre>

<h3 id="mathmaps">Math Maps</h3>
<p>This endpoint retrieves all math maps as JSON.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">GET http://localhost:1337/mathmaps</code>
</p>

<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    [
      {
        "name": "units",
        "createdAt": "2015-06-10T14:01:35.505Z",
        "updatedAt": "2015-06-10T14:01:35.505Z",
        "id": "5578433f6eb5d2ba1bfe3144"
      },
      {
        "name": "functions",
        "createdAt": "2015-06-10T14:01:35.506Z",
        "updatedAt": "2015-06-10T14:01:35.506Z",
        "id": "5578433f6eb5d2ba1bfe3145"
      },
      {
        "name": "symbols",
        "createdAt": "2015-06-10T14:01:35.507Z",
        "updatedAt": "2015-06-10T14:01:35.507Z",
        "id": "5578433f6eb5d2ba1bfe3146"
      }
    ]
</pre>

<h3 id="mathmap-categories">Math Map Categories</h3>
<p>This endpoint retrieves a math map's categories as JSON.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">GET http://localhost:1337/mathmap/categories/{id}</code>
</p>

<h4>Query Parameters</h4>
<table class="table table-bordered">
    <thead>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required?</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>id</td>
            <td>Id of Math Map</td>
            <td>Yes</td>
        </tr>
    </tbody>
</table>

<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    [
      {
        "mathMap": "5578433f6eb5d2ba1bfe3146",
        "category": "greek-mathfonts",
        "createdAt": "2015-06-10T14:01:35.533Z",
        "updatedAt": "2015-06-10T14:01:35.533Z",
        "id": "5578433f6eb5d2ba1bfe3147"
      },
      {
        "mathMap": "5578433f6eb5d2ba1bfe3146",
        "category": "latin-lower-double-accent",
        "createdAt": "2015-06-10T14:01:35.534Z",
        "updatedAt": "2015-06-10T14:01:35.534Z",
        "id": "5578433f6eb5d2ba1bfe3148"
      },
      ...
    ]
</pre>

<h3 id="mathmap-category-rules">Math Map Category Rules</h3>
<p>This endpoint retrieves a math map category's rules as JSON.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">GET http://localhost:1337/mathmapcategory/rules/{id}</code>
</p>

<h4>Query Parameters</h4>
<table class="table table-bordered">
    <thead>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required?</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>id</td>
            <td>Id of Math Map Category</td>
            <td>Yes</td>
        </tr>
    </tbody>
</table>

<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    [
      {
        "mappings": [
          {
            "createdAt": "2015-06-10T14:02:16.772Z",
            "rule": "557843416eb5d2ba1bfe3459",
            "ruleSet": "5578433f6eb5d2ba1bfe3142",
            "speak": "combining a",
            "style": "short",
            "updatedAt": "2015-06-10T14:02:21.157Z",
            "id": "557843686eb5d2ba1bfe5df3"
          },
          {
            "createdAt": "2015-06-10T14:02:10.593Z",
            "rule": "557843416eb5d2ba1bfe3459",
            "ruleSet": "5578433f6eb5d2ba1bfe3142",
            "speak": "combining latin small letter a",
            "style": "default",
            "updatedAt": "2015-06-10T14:02:12.722Z",
            "id": "557843626eb5d2ba1bfe58d9"
          }
        ],
        "mathMapCategory": "5578433f6eb5d2ba1bfe3149",
        "category": "Mn",
        "key": "0363",
        "names": null,
        "createdAt": "2015-06-10T14:01:37.505Z",
        "updatedAt": "2015-06-10T14:01:37.505Z",
        "id": "557843416eb5d2ba1bfe3459"
      },
      {
        "mappings": [
          {
            "createdAt": "2015-06-10T14:02:13.431Z",
            "rule": "557843416eb5d2ba1bfe345a",
            "ruleSet": "5578433f6eb5d2ba1bfe3142",
            "speak": "combining latin small letter g",
            "style": "default",
            "updatedAt": "2015-06-10T14:02:26.745Z",
            "id": "557843656eb5d2ba1bfe5b62"
          },
          {
            "createdAt": "2015-06-10T14:01:55.067Z",
            "rule": "557843416eb5d2ba1bfe345a",
            "ruleSet": "5578433f6eb5d2ba1bfe3142",
            "speak": "combining g",
            "style": "short",
            "updatedAt": "2015-06-10T14:02:10.109Z",
            "id": "557843536eb5d2ba1bfe4c74"
          }
        ],
        "mathMapCategory": "5578433f6eb5d2ba1bfe3149",
        "category": "Mn",
        "key": "1DDA",
        "names": null,
        "createdAt": "2015-06-10T14:01:37.505Z",
        "updatedAt": "2015-06-10T14:01:37.505Z",
        "id": "557843416eb5d2ba1bfe345a"
      },
      ...
    ]
</pre>

<h3 id="create-mapping">Create Mapping</h3>
<p>This endpoint creates a mapping for the given rule and rule set.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">POST http://localhost:1337/mapping</code>
</p>

<h4>Post Parameters</h4>
<table class="table table-bordered">
    <thead>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required?</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>rule</td>
            <td>ID of rule</td>
            <td>Yes</td>
        </tr>
        <tr>
            <td>ruleSet</td>
            <td>ID of rule set</td>
            <td>Yes</td>
        </tr>
        <tr>
            <td>style</td>
            <td>string (ex: brief, super brief, default)</td>
            <td>Yes</td>
        </tr>
        <tr>
            <td>speak</td>
            <td>what to say for the given style</td>
            <td>Yes</td>
        </tr>
    </tbody>
</table>

<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    <code>
        {
          "rule": "5575da95cce08ab91be7cf74",
          "ruleSet": "5575da95cce08ab91be7cf59",
          "style": "newstyle",
          "speak": "log",
          "createdAt": "2015-06-08T18:23:43.042Z",
          "updatedAt": "2015-06-08T18:23:43.042Z",
          "id": "5575ddaf74585a341cd4c216"
        }
    </code>
</pre>

<h3 id="update-mapping">Update Mapping</h3>
<p>This endpoint updates a mapping.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">PUT http://localhost:1337/mapping</code>
</p>

<h4>Query Parameters</h4>
<table class="table table-bordered">
    <thead>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required?</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>id</td>
            <td>ID of mapping</td>
            <td>Yes</td>
        </tr>
        <tr>
            <td>speak</td>
            <td>What to say for the style.</td>
            <td>Yes</td>
        </tr>
    </tbody>
</table>

<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    <code>
        [
          {
            "rule": "5575da95cce08ab91be7cf74",
            "ruleSet": "5575da95cce08ab91be7cf59",
            "style": "newstyle",
            "speak": "log",
            "createdAt": "2015-06-08T18:23:43.042Z",
            "updatedAt": "2015-06-08T18:32:00.875Z",
            "id": "5575ddaf74585a341cd4c216"
          }
        ]
    </code>
</pre>

<h3 id="rule-mappings">Rule Mappings</h3>
<p>This endpoint returns a list of all existing mappings for the given rule.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">GET http://localhost:1337/rule/mappings/{id}</code>
</p>

<h4>Query Parameters</h4>
<table class="table table-bordered">
    <thead>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required?</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>id</td>
            <td>ID of Rule</td>
            <td>Yes</td>
        </tr>
    </tbody>
</table>

<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    <code>
        [
          {
            "rule": "5575da95cce08ab91be7cf74",
            "ruleSet": "5575da95cce08ab91be7cf59",
            "createdAt": "2015-06-08T18:10:31.676Z",
            "speak": "hyperbolic sine function",
            "style": "default",
            "updatedAt": "2015-06-08T18:10:34.928Z",
            "id": "5575da97cce08ab91be7d336"
         },
         {
            "rule": "5575da95cce08ab91be7cf74",
            "ruleSet": "5575da95cce08ab91be7cf59",
            "createdAt": "2015-06-08T18:10:34.047Z",
            "speak": "hyperbolic sine",
            "style": "short",
            "updatedAt": "2015-06-08T18:10:38.493Z",
            "id": "5575da9acce08ab91be7d740"
          },
          {
            "rule": "5575da95cce08ab91be7cf74",
            "ruleSet": "5575da95cce08ab91be7cf59",
            "style": "newstyle",
            "speak": "log",
            "createdAt": "2015-06-08T18:23:43.042Z",
            "updatedAt": "2015-06-08T18:32:00.875Z",
            "id": "5575ddaf74585a341cd4c216"
          } 
         ]
    </code>
</pre>

<h3 id="rule">Create Rule Set</h3>
<p>This endpoint creates a rule set.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">POST http://localhost:1337/ruleset</code>
</p>

<h4>Post Parameters</h4>
<table class="table table-bordered">
    <thead>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required?</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>name</td>
            <td>Name of ruleset</td>
            <td>Yes</td>
        </tr>
        <tr>
            <td>baseRuleSet</td>
            <td>ID of Rule Set to extend</td>
            <td>No</td>
        </tr>
        <tr>
            <td>status</td>
            <td>Status of Rule Set (Pending or Live)</td>
            <td>Yes</td>
        </tr>
        <tr>
            <td>permission</td>
            <td>Permission for Rule Set (Private or Public)</td>
            <td>Yes</td>
        </tr>
    </tbody>
</table>

<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    <code>
        {
          "name": "New Ruleset",
          "baseRuleSet": null,
          "status": "Pending",
          "permission": "Private",
          "createdAt": "2015-06-05T14:40:44.929Z",
          "updatedAt": "2015-06-05T14:40:44.929Z",
          "id": "5571b4ecdc4063ae06581460"
        }
    </code>
</pre>

<h3 id="mappings">Mappings</h3>
<p>This endpoint retrieves an array of mappings for the given rule.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">GET http://localhost:1337/rule/mappings/{id}</code>
</p>

<h4>Query Parameters</h4>
<table class="table table-bordered">
    <thead>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required?</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>id</td>
            <td>Id of rule</td>
            <td>Yes</td>
        </tr>
    </tbody>
</table>

<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    <code>
        [
          {
            "rule": "556f4dbecc567ef81b8b29f5",
            "ruleSet": "556f4dbecc567ef81b8b29d5",
            "createdAt": "2015-06-03T18:56:06.595Z",
            "speak": "estimated symbol",
            "style": "default",
            "updatedAt": "2015-06-03T18:56:12.264Z",
            "id": "556f4dc6cc567ef81b8b3c42"
          },
          {
            "rule": "556f4dbecc567ef81b8b29f5",
            "ruleSet": "556f4dbecc567ef81b8b29d5",
            "createdAt": "2015-06-03T18:56:08.354Z",
            "speak": "estimated",
            "style": "short",
            "updatedAt": "2015-06-03T18:56:20.271Z",
            "id": "556f4dc8cc567ef81b8b3fe3"
          }
        ]
    </code>
</pre>


<h3 id="rulesets">RuleSets</h3>
<p>This endpoint retrieves a list of all rule sets.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">GET http://localhost:1337/rulesets</code>
</p>

<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    <code>
        [
          {
            "name": "default",
            "status": "Live",
            "permission": "Public",
            "createdAt": "2015-06-03T18:55:58.277Z",
            "updatedAt": "2015-06-03T18:55:58.277Z",
            "id": "556f4dbecc567ef81b8b29d5"
          },
          {
            "name": "mathspeak",
            "status": "Live",
            "permission": "Public",
            "createdAt": "2015-06-03T18:55:58.281Z",
            "updatedAt": "2015-06-03T18:55:58.281Z",
            "id": "556f4dbecc567ef81b8b29d6"
          },
          {
            "name": "physics",
            "status": "Live",
            "permission": "Public",
            "createdAt": "2015-06-03T18:56:00.329Z",
            "updatedAt": "2015-06-03T18:56:00.329Z",
            "id": "556f4dc0cc567ef81b8b2df0"
          }
        ]
    </code>
</pre>

<h3 id="rules">Rules</h3>
<p>This endpoint retrieves a list of all rules.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">GET http://localhost:1337/rules</code>
</p>


<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    <code>
        [
          {
            "mappings": [
              {
                "createdAt": "2015-06-03T18:56:11.419Z",
                "rule": "556f4dbecc567ef81b8b29e7",
                "ruleSet": "556f4dbecc567ef81b8b29d5",
                "speak": "prescription take",
                "style": "default",
                "updatedAt": "2015-06-03T18:56:15.487Z",
                "id": "556f4dcbcc567ef81b8b45bb"
              }
            ],
            "mathMapCategory": "556f4dbecc567ef81b8b29de",
            "category": "So",
            "key": "211E",
            "names": null,
            "createdAt": "2015-06-03T18:55:58.354Z",
            "updatedAt": "2015-06-03T18:55:58.354Z",
            "id": "556f4dbecc567ef81b8b29e7"
          },
          {
            "mappings": [
              {
                "createdAt": "2015-06-03T18:56:01.749Z",
                "rule": "556f4dbecc567ef81b8b29e8",
                "ruleSet": "556f4dbecc567ef81b8b29d5",
                "speak": "versicle",
                "style": "default",
                "updatedAt": "2015-06-03T18:56:08.577Z",
                "id": "556f4dc1cc567ef81b8b3347"
              }
            ],
            "mathMapCategory": "556f4dbecc567ef81b8b29de",
            "category": "So",
            "key": "2123",
            "names": null,
            "createdAt": "2015-06-03T18:55:58.355Z",
            "updatedAt": "2015-06-03T18:55:58.355Z",
            "id": "556f4dbecc567ef81b8b29e8"
          },
          ...
        ]
    </code>
</pre>

<h3 id="countries">Countries</h3>
<p>This endpoint retrieves a list of all countries.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">GET http://localhost:1337/countries</code>
</p>


<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    <code>
        [
          {
            "code": "AX",
            "name": "Åland Islands",
            "createdAt": "2015-06-05T14:27:43.947Z",
            "updatedAt": "2015-06-05T14:27:43.947Z",
            "id": "5571b1dfdc4063ae0658133e"
          },
          {
            "code": "AO",
            "name": "Angola",
            "createdAt": "2015-06-05T14:27:43.947Z",
            "updatedAt": "2015-06-05T14:27:43.947Z",
            "id": "5571b1dfdc4063ae0658133f"
          },
          {
            "code": "AM",
            "name": "Armenia",
            "createdAt": "2015-06-05T14:27:43.948Z",
            "updatedAt": "2015-06-05T14:27:43.948Z",
            "id": "5571b1dfdc4063ae06581340"
          },
          ...
        ]
    </code>
</pre>

<h3 id="states">States</h3>
<p>This endpoint retrieves a list of all states.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">GET http://localhost:1337/states</code>
</p>


<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    <code>
        [
          {
            "code": "AL",
            "name": "Alabama",
            "createdAt": "2015-06-05T14:26:46.218Z",
            "updatedAt": "2015-06-05T14:26:46.218Z",
            "id": "5571b1a68e809798066f6ae2"
          },
          {
            "code": "CA",
            "name": "California",
            "createdAt": "2015-06-05T14:27:43.941Z",
            "updatedAt": "2015-06-05T14:27:43.941Z",
            "id": "5571b1dfdc4063ae06581333"
          },
          {
            "code": "FM",
            "name": "Federated States Of Micronesia",
            "createdAt": "2015-06-05T14:27:43.943Z",
            "updatedAt": "2015-06-05T14:27:43.943Z",
            "id": "5571b1dfdc4063ae06581334"
          },
          ...
        ]
    </code>
</pre>

<h3 id="speech">Speech</h3>
<p>This endpoint returns the text description of the given MathML.</p>
<p>Note: the speech rule engine caches it's rule sets so you must do an export to test your changes.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">POST http://localhost:1337/speech</code>
</p>

<h4>Post Parameters</h4>
<table class="table table-bordered">
    <thead>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Required?</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>style</td>
            <td>Preferred style.</td>
            <td>Yes</td>
        </tr>
        <tr>
            <td>ruleset</td>
            <td>Name of Rule Set (Ex. default or mathspeak)</td>
            <td>Yes</td>
        </tr>
        <tr>
            <td>mml</td>
            <td>MathML to convert to text description</td>
            <td>Yes</td>
        </tr>
    </tbody>
</table>

<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    <code>
       "latin small letter a log b"
    </code>
</pre>

<h3 id="export-rulesets">Export Rulesets</h3>
<p>This endpoint exports the rule sets for use by the speech rule engine and restarts the server so that the changes are picked up.</p>
<p>Note: this must be called before testing your changes with the /speech endpoint.</p>

<h4>HTTP Request</h4>
<p>
    <code class="prettyprint">POST http://localhost:1337/ruleset/export</code>
</p>

<h4>Response</h4>
<p>The above command returns JSON structured like this:</p>
<pre class="highlight json">
    <code>
       "Exporting. Please wait while the rulesets are exported. The server will restart in 1 minute."
    </code>
</pre>
