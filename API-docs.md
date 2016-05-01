<html>
  <head>
    <title>APIs for the FrontEnd - Workbook</title>
    <script src="https://use.typekit.net/raf1vki.js"></script>
    <script>try{Typekit.load({ async: true });}catch(e){}</script>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
    <link rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/prism/0.0.1/prism.min.css">
    <link rel='stylesheet' href='/stylesheets/style.css' />
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.5.0/css/font-awesome.min.css">
    <script src='https://cdnjs.cloudflare.com/ajax/libs/jquery/3.0.0-alpha1/jquery.min.js'></script>
    <script src='//cdnjs.cloudflare.com/ajax/libs/prism/0.0.1/prism.min.js'></script>
    <script src='/javascripts/bundle.js'></script>
    <script src='/javascripts/ace.js'></script>
    <script type="text/javascript" src='https://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js'></script>
  </head>
  <body class="main ">
    <nav class="navbar navbar-fixed-top">
  <div class="container-fluid navbar-dark">
    <div class="navbar-header">
      <button type="button" class="navbar-toggle collapsed btn-white-outline" data-toggle="collapse" data-target="#bs-example-navbar-collapse-1" aria-expanded="false">
        <span class="sr-only">Toggle navigation</span>
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
      </button>
      <a class="navbar-brand" href="/">
        <span><img src="#" width="130px"></span>
        <span class="logo-text">Workbook</span>
      </a>
    </div>

    <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
      <ul class="nav navbar-nav navbar-right">
        
          <li class="dropdown">
            <a href="#" class="dropdown-toggle" data-toggle="dropdown" role="button" aria-haspopup="true" aria-expanded="false"><img src="//www.gravatar.com/avatar/b056cb4ee0b22f132b682935a3d13531" class="img-profile">
              <div class="user-name">Ishtiaq Hussain <i class='fa fa-caret-down'></i></div>
            </a>
            <ul class="dropdown-menu">
              
                <li><a href='/cohorts/67/exercises'>Exercises</a></li>
              
              <li><a href="/auth/signout">Sign out</a></li>
            </ul>
          </li>
        
      </ul>
    </div>
  </div>
</nav>


    <main class="container-fluid main-content">
      

<div class="row">
  <aside class="col-sm-3 hidden-xs chapter-list-container" id="sidebar-content"></aside>
<script type='text/javascript'>
  var Sidebar = React.createFactory(ArticlesSidebar);
  var articleSidebar = new Sidebar({
    articlesUrl: '/proxy?path=/api/v1/curriculums/52/articles?filter=published',
    cohortId: '67'
  });
  ReactDOM.render(articleSidebar, document.getElementById('sidebar-content'));
</script>

  <article class="col-sm-offset-3 col-sm-9 col-xs-12">
    <div class="page-header">
      <h2>APIs for the FrontEnd</h2>
    </div>

    <ul class='nav nav-tabs'>
      <li role="presentation" class="active"><a href="#tab-content" data-toggle="tab">Content</a></li>

      
      <li role="presentation"><a href="#tab-mastery" data-toggle="tab">Mastery</a></li>
      

      <li role="presentation"><a href="#tab-exercises" data-toggle="tab">Exercises</a></li>
      <li role="presentation"><a href="#tab-questions" data-toggle="tab">Questions</a></li>
      <li role="presentation"><a href="#tab-notes" data-toggle="tab">Notes</a></li>
      
      <li role="presentation"><a id="toggle-nav" href="#">Toggle Navbar</a></li>
    </ul>

    <div class="tab-content">
      <div class="tab-pane active markdown-text" id="tab-content">
        
          <h1 id="apis-from-the-front-end">APIs From the Front End</h1>
<h1 id="get-ready">Get Ready</h1>
<h2 id="entry-ticket">Entry Ticket</h2>
<p>Before you start this Learning Experience, you should be familiar with:</p>
<ul>
<li>DOM Manipulation using JavaScript.</li>
<li>AJAX with JavaScript and JQuery.</li>
<li>The basics of HTTP.</li>
</ul>
<h2 id="materials-setup">Materials / Setup</h2>
<p>During this Learning Experience, you&#39;ll likely want to use the following materials:</p>
<ul>
<li><a href="http://omdbapi.com/">Online Movie Database API documentation</a></li>
<li><a href="https://www.getpostman.com/">Postman</a></li>
</ul>
<h2 id="objectives">Objectives</h2>
<p>After this Learning Experience students should:</p>
<ul>
<li>Define the term API.</li>
<li>Define the term &quot;Service Oriented Architecture&quot; </li>
<li>Use the OMDB API to fetch information about movies.</li>
</ul>
<h2 id="key-terms">Key Terms</h2>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Application_programming_interface">API - &quot;Application Program Interface&quot;</a></li>
<li><a href="https://en.wikipedia.org/wiki/Service-oriented_architecture">Service Oriented Architecture</a></li>
<li><a href="https://en.wikipedia.org/wiki/Representational_state_transfer">REST - &quot;REpresentational State Transfer&quot;</a></li>
</ul>
<h1 id="coursework">Coursework</h1>
<h2 id="introduction">Introduction</h2>
<p>API, or Application Program Interface, is a broad term used to describe any set of protocols for interacting with a computer program. These protocols can be thought of as a contract between two programs the <strong>client</strong> program and the <strong>server</strong> program. An API allows the client program to send requests to the server program, and the contract defines how the server will respond to that request.</p>
<p>In web development, more often than not, the client program is a web browser running a JavaScript application and the server program is a web server. Furthermore, the term API is frequently used by web developers to refer to a specific type of API. One which provides raw data based on the request parameters of an HTTP request. </p>
<h3 id="apis-and-the-dynamic-web">APIs and the Dynamic Web</h3>
<p>With the growing popularity of JavaScript and dynamic websites, there has been an increased need for <strong>client</strong> applications to request and manipulate data directly. In the 1990&#39;s version of the internet, communication between browsers and web servers was largely limited to HTML &amp; CSS. If the HTML needed to have any information from the webserver&#39;s database that information would be encoded to the HTML before the page rendered. </p>
<p><img src="http://i.imgur.com/VbuGgIn.png" alt=""></p>
<p>If the user needed to get any new information, the browser would request a new page, and the server would encode that information into the HTML for that page. Imagine clicking &quot;next page&quot; on a search engine - the page reloads after the webserver fetches the paginated results. </p>
<p>With JavaScript, an API, and AJAX we can allow our user to stay on the page, and request the new data. This time imagine Facebook&#39;s infinite scroll feature. When we get to the bottom of the page, Facebook&#39;s JavaScript triggers an API request, and dynamically inserts HTML for that data into the page!</p>
<h3 id="multiple-data-sources">Multiple Data Sources</h3>
<p>Not only do API&#39;s allow us to fetch data from our own webserver (as in Facebook&#39;s infinite scroll) but it&#39;s also possible to use multiple APIs in a single page. Say we wanted to gather information from OMDB, Spotify, and Facebook all onto our web application. We could use the OMDB API, Facebook API, and Spotify API in conjunction to create an experience using data from all of these sources. </p>
<h3 id="an-example-request-omdb-api">An Example Request - OMDB API</h3>
<p>One fantaistic API is the OMDB API. The <strong>contract</strong> for this API is defined in the <a href="http://omdbapi.com/">OMBD API documentation</a>. After reading the documentation, we determine that we can use the query parameter <code>t</code> to search the database for movies with a specific title. Lets search IMDB for Game of Thrones:</p>
<p><a href="http://www.omdbapi.com/?t=Game of Thrones">http://www.omdbapi.com/?t=Game of Thrones</a></p>
<p>We can make this request in Postman, or our browser, or through AJAX. Regardless, the same information will be returned to us. It&#39;s the following JSON:</p>
<pre><code>{
  &quot;Title&quot;: &quot;Game of Thrones&quot;,
  &quot;Year&quot;: &quot;2011–&quot;,
  &quot;Rated&quot;: &quot;TV-MA&quot;,
  &quot;Released&quot;: &quot;17 Apr 2011&quot;,
  &quot;Runtime&quot;: &quot;56 min&quot;,
  &quot;Genre&quot;: &quot;Adventure, Drama, Fantasy&quot;,
  &quot;Director&quot;: &quot;N/A&quot;,
  &quot;Writer&quot;: &quot;David Benioff, D.B. Weiss&quot;,
  &quot;Actors&quot;: &quot;Peter Dinklage, Lena Headey, Emilia Clarke, Kit Harington&quot;,
  &quot;Plot&quot;: &quot;Several noble families fight for control of the mythical land of Westeros.&quot;,
  &quot;Language&quot;: &quot;English&quot;,
  &quot;Country&quot;: &quot;USA&quot;,
  &quot;Awards&quot;: &quot;Won 1 Golden Globe. Another 133 wins &amp; 248 nominations.&quot;,
  &quot;Poster&quot;: &quot;http://ia.media-imdb.com/images/M/MV5BNTgxOTI4NzY2M15BMl5BanBnXkFtZTgwMjY3MTM2NDE@._V1_SX300.jpg&quot;,
  &quot;Metascore&quot;: &quot;N/A&quot;,
  &quot;imdbRating&quot;: &quot;9.5&quot;,
  &quot;imdbVotes&quot;: &quot;868,876&quot;,
  &quot;imdbID&quot;: &quot;tt0944947&quot;,
  &quot;Type&quot;: &quot;series&quot;,
  &quot;Response&quot;: &quot;True&quot;
}
</code></pre><p>Try searching for a few of your favorite movies using the OMDB API and Postman!</p>
<h3 id="apis-and-ajax">APIs and AJAX</h3>
<p>JavaScript applications fetch data from APIs using AJAX. Lets fetch the same information about Game of Thrones using JQuery&#39;s <code>.ajax()</code> function:</p>
<pre><code>$.ajax({
  url: &#39;https://www.omdbapi.com/?t=Game of Thrones&#39;,
  method: &quot;GET&quot;,
  success: function(data) {
    console.log(data.imdbRating);
    console.log(data.imdbID);
    console.log(data.Actors);
  }
});
</code></pre><p>As you can see it&#39;s delightfully simple to use the OMDB API to get interesting data about a movie or show, and use it in our JavaScript application!</p>
<h3 id="rest-representational-state-transfer">REST - REpresentational State Transfer</h3>
<p>The REST pattern, short for Representation State Transfer, is a series of rules for an API to follow. Not all APIs follow this pattern, and some only follow some of the rules, but REST is an extremely common pattern for APIs. APIs that follow all of the REST rules are reffered to as &quot;RESTful services&quot;. </p>
<p>REST requires several HTTP methods to have specific meaning, as well as follow some additional constraints. Some of the most commonly adhered to constraints of REST are:</p>
<h4 id="client-and-server-have-separate-concerns">Client and Server Have Separate Concerns</h4>
<p>In RESTful services the server does not care about user interface, it is only concerned with raw data. A truly RESTful service will never encode information about <strong>how</strong> to display something, it will only tell you what something is. </p>
<h4 id="requests-are-stateless">Requests are Stateless</h4>
<p>Any client (web browser, curl, Postman ...) can make the same request and recieve an identical response from the server. There can never be context outside of the request itself. This means RESTful servers don&#39;t deal with cookies, sessions, or anything that is not a part of the HTTP request being served. </p>
<h4 id="get-post-put-and-delete-have-explicit-meaning">GET, POST, PUT, and DELETE Have Explicit Meaning</h4>
<p>Wikipedia has a wondeful table about the special meaning of HTTP methods in a RESTful service. </p>
<table class="table table-bordered table-striped">
<caption>RESTful API HTTP methods</caption>
<tbody><tr>
<th>Resource</th>
<th>GET</th>
<th>PUT</th>
<th>POST</th>
<th>DELETE</th>
</tr>
<tr>
<th>Collection URI, such as <code><a href="http://api.example.com/resources/">http://api.example.com/resources/</a></code></th>
<td><b>List</b> the URIs and perhaps other details of the collection&#39;s members.</td>
<td><b>Replace</b> the entire collection with another collection.</td>
<td><b>Create</b> a new entry in the collection. The new entry&#39;s URI is assigned automatically and is usually returned by the operation.<sup id="cite_ref-thereisnorightway_10-0" class="reference"><a href="#cite_note-thereisnorightway-10"><span>[</span>10<span>]</span></a></sup></td>
<td><b>Delete</b> the entire collection.</td>
</tr>
<tr>
<th>Element URI, such as <code><a href="http://api.example.com/resources/item17">http://api.example.com/resources/item17</a></code></th>
<td><b>Retrieve</b> a representation of the addressed member of the collection, expressed in an appropriate Internet media type.</td>
<td><b>Replace</b> the addressed member of the collection, or if it does not exist, <b>create</b> it.</td>
<td>Not generally used. Treat the addressed member as a collection in its own right and <b>create</b> a new entry in it.<sup id="cite_ref-thereisnorightway_10-1" class="reference"><a href="#cite_note-thereisnorightway-10"><span>[</span>10<span>]</span></a></sup></td>
<td><b>Delete</b> the addressed member of the collection.</td>
</tr>
</tbody>
</table>

<p>Knowing about REST is useful, it can often help a developer predict what the response from any given API might be. Memorizing the meaning of these methods might not be incredibly useful, but knowing the exist will surely help you when you want to use APIs to do more than just fetch data.</p>
<h3 id="service-oriented-architecture">Service Oriented Architecture</h3>
<p>As APIs (which are sometimes called <strong>services</strong>) become more ubiqutous on the web, a new form of web-server architecture is gaining popularity. Etsy, Facebook, and AirBnB all use the this &quot;service oriented architecture&quot; to power their web applications. At it&#39;s heart an &quot;SOA&quot; is a design where as much of the program logic as is possible takes place in the client, and the web server has only 2 tasks:</p>
<ol>
<li>Serve the initial HTML/CSS/JavaScript to boostrap the application.</li>
<li>Respond to API requests for data. </li>
</ol>
<p>SOA&#39;s have the benefit of being just as capable of sending JSON to a phone or tablet as JSON, and gives mobile and web applications a common language for fetching data. It also frees &quot;server side&quot; engineers to focus on doing a couple of things <strong>very well</strong>, while pushing the responsiblities of design, and UX, to the front end developers. </p>
<h2 id="more-examples">More Examples</h2>
<p>Go to this github repository and look at the code in app.js. There you will find more examples of using different APIs. </p>
<p><a href="https://github.com/gSchool/front-end-api-examples/">https://github.com/gSchool/front-end-api-examples/</a></p>
<p>Clone the repo and run the code </p>
<pre><code>$ git clone git@github.com:gSchool/front-end-api-examples.git
$ cd front-end-api-examples
$ python -m SimpleHTTPServer
</code></pre><p>In your browser navigate to <a href="http://localhost:8000">http://localhost:8000</a> to see the code run. </p>
<p><a href="https://github.com/gSchool/front-end-api-examples/">https://github.com/gSchool/front-end-api-examples/</a></p>
<p>Try changing the parameters of the API requests. How does the data change? </p>
<h2 id="assessments-exercises">Assessments / Exercises</h2>
<p><a href="https://github.com/gSchool/spotify-albums-and-tracks">Spotify API Usage</a></p>
<h2 id="questions-for-further-exploration">Questions For Further Exploration</h2>
<ul>
<li>What is the the main purpose of a RESTful API?</li>
<li>Why might a company prefer a Service Oriented Architecture to the older &quot;always serve HTML&quot; pattern?<ul>
<li>Can you think of an instance where the old pattern might be preferable?</li>
</ul>
</li>
<li>Whats an API you <strong>wish</strong> you had access to?</li>
</ul>

        
      </div>

      
      <div class="tab-pane" id="tab-mastery">
        
<br/><br/>
<div id='student-mastery'></div>
<script type='text/javascript'>
  var StudentMastery = React.createFactory(StudentMastery);
  var studentMastery = new StudentMastery({
    successCriteria: [{"id":10345,"assessing_questions":[{"id":843,"success_criterion_id":10345,"question_type":"text","question":"What is the difference between XHR and AJAX?","answers":[],"correct_answer":"","created_at":"2016-04-13T21:43:17.807Z","updated_at":"2016-04-14T05:06:00.470Z","uuid":"f01f17c4-8436-4ef1-a993-86c2dd103995"},{"id":844,"success_criterion_id":10345,"question_type":"text","question":"What is the difference between $.get() and $.getJSON?","answers":[],"correct_answer":"$.getJSON includes dataType: 'json'","created_at":"2016-04-13T21:43:17.809Z","updated_at":"2016-04-14T05:06:00.491Z","uuid":"d9e1332c-36b8-427e-a5a4-090d0af7a16f"},{"id":845,"success_criterion_id":10345,"question_type":"textarea","question":"Make a POST request using AJAX to http://api.test.com/users and send the object {username:\"testing\"} to the server","answers":[],"correct_answer":"","created_at":"2016-04-13T21:43:17.812Z","updated_at":"2016-04-14T05:06:00.507Z","uuid":"6606362f-e832-417f-a7b6-21a15d948668"},{"id":846,"success_criterion_id":10345,"question_type":"textarea","question":"Using $.ajax() make a PUT request to http://api.test.com/users/3 and send the object {username: \"newUser\"} to the server","answers":[],"correct_answer":"","created_at":"2016-04-13T21:43:17.814Z","updated_at":"2016-04-14T05:06:00.525Z","uuid":"f852f110-3f39-4481-a6ab-f15523948089"},{"id":847,"success_criterion_id":10345,"question_type":"textarea","question":"Using the XHR object, make a GET request to http://api.test.com/users and console.log the response. Make sure you handle any errors with the request/response","answers":[],"correct_answer":"","created_at":"2016-04-13T21:43:17.817Z","updated_at":"2016-04-14T05:06:00.547Z","uuid":"db248d55-3824-422b-b588-e00a1ed1e012"}],"assessing_question_answers":{},"name":"Fetch and send JSON with AJAX","score":"-","comments":""}],
  });
  ReactDOM.render(studentMastery, document.getElementById('student-mastery'));
</script>

      </div>
      

      <div class="tab-pane" id="tab-exercises">
        
<br/><br/>
<div id='exercises-tab-content'></div>
<script type='text/javascript'>
  var ArticleExercises = React.createFactory(ArticleExercises);
  var articleExercises = new ArticleExercises({
    exercisesUrl: '/api/v1/cohorts/67/articles/' + 2632 + '/exercises'
  });
  ReactDOM.render(articleExercises, document.getElementById('exercises-tab-content'));
</script>
<br/><br/>

      </div>
      <div class="tab-pane" id="tab-questions">
        
<br/><br/>
<div id='assessing-questions'></div>
<script type='text/javascript'>
  var Assessment = React.createFactory(AssessingQuestions);
  var assessingQuestions = new Assessment({
    assessingQuestionsUrl: '/proxy?path=/api/v1/cohorts/67/assessing_questions',
    successCriteria: [{"id":10345,"assessing_questions":[{"id":843,"success_criterion_id":10345,"question_type":"text","question":"What is the difference between XHR and AJAX?","answers":[],"correct_answer":"","created_at":"2016-04-13T21:43:17.807Z","updated_at":"2016-04-14T05:06:00.470Z","uuid":"f01f17c4-8436-4ef1-a993-86c2dd103995"},{"id":844,"success_criterion_id":10345,"question_type":"text","question":"What is the difference between $.get() and $.getJSON?","answers":[],"correct_answer":"$.getJSON includes dataType: 'json'","created_at":"2016-04-13T21:43:17.809Z","updated_at":"2016-04-14T05:06:00.491Z","uuid":"d9e1332c-36b8-427e-a5a4-090d0af7a16f"},{"id":845,"success_criterion_id":10345,"question_type":"textarea","question":"Make a POST request using AJAX to http://api.test.com/users and send the object {username:\"testing\"} to the server","answers":[],"correct_answer":"","created_at":"2016-04-13T21:43:17.812Z","updated_at":"2016-04-14T05:06:00.507Z","uuid":"6606362f-e832-417f-a7b6-21a15d948668"},{"id":846,"success_criterion_id":10345,"question_type":"textarea","question":"Using $.ajax() make a PUT request to http://api.test.com/users/3 and send the object {username: \"newUser\"} to the server","answers":[],"correct_answer":"","created_at":"2016-04-13T21:43:17.814Z","updated_at":"2016-04-14T05:06:00.525Z","uuid":"f852f110-3f39-4481-a6ab-f15523948089"},{"id":847,"success_criterion_id":10345,"question_type":"textarea","question":"Using the XHR object, make a GET request to http://api.test.com/users and console.log the response. Make sure you handle any errors with the request/response","answers":[],"correct_answer":"","created_at":"2016-04-13T21:43:17.817Z","updated_at":"2016-04-14T05:06:00.547Z","uuid":"db248d55-3824-422b-b588-e00a1ed1e012"}],"assessing_question_answers":{},"name":"Fetch and send JSON with AJAX","score":"-","comments":""}],
  });
  ReactDOM.render(assessingQuestions, document.getElementById('assessing-questions'));
</script>

      </div>

      <div class="tab-pane" id="tab-notes">
        <div id="submit-note"></div>
<script type='text/javascript'>
  var Note = React.createFactory(ArticleNote);
  var contents = "";
  var note = new Note({
    actionUrl: "/proxy?path=/api/v1/articles/2632/notes",
    content: contents["contents"]
  });
  ReactDOM.render(note, document.getElementById("submit-note"));
</script>

      </div>
      
    </div>
  </article>
</div>
    </main>
    </body>
</html>
