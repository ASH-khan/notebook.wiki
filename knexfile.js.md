
<!DOCTYPE html>
<html>
  <head>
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
        <span><img src="/images/galvanize-logo.svg" width="130px"></span>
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
      <h2>Knex</h2>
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
        
          <p><img src="http://knexjs.org/docs/images/knex.png" style="background:white;border:none;width:100%;padding:30px;"/></p>
<p>The &quot;batteries included&quot; SQL query builder.</p>
<hr>
<h1 id="objectives">Objectives</h1>
<ul>
<li><p>Define what a query builder is and what some of the benefits are to using one</p>
</li>
<li><p>Understand how to set up a project with knex and the knex CLI</p>
</li>
<li><p>Write migrations to create and alter tables</p>
</li>
<li><p>Perform CRUD on a resource using Knex methods</p>
</li>
</ul>
<hr>
<h2 id="what-is-a-query-builder-">What is a query builder?</h2>
<ul>
<li><p>A software library that allows the use of objects and methods to write SQL queries in an database agnostic way.</p>
</li>
<li><p>Individual parts of a SQL statement are specified using objects and methods. Parts are then assembled into a valid SQL query.</p>
</li>
<li><p>Query builders are best used when you need to assemble a SQL statement based on conditional logic in your application.</p>
</li>
</ul>
<hr>
<h2 id="why-use-a-query-builder-">Why use a query builder?</h2>
<ul>
<li><p>Avoid long concatenated strings in code.</p>
</li>
<li><p>Build complex SQL statements programmatically</p>
</li>
<li><p>Automatically quotes table names and columns to prevent conflict with SQL reserved words and special characters.</p>
</li>
<li><p>Automatically escapes parameters to reduce risk of SQL injection attacks</p>
</li>
<li><p>Provides DB abstraction, simplifying migration to different DB platforms</p>
</li>
</ul>
<hr>
<h1 id="examples">Examples</h1>
<hr>
<h3 id="select">SELECT</h3>
<pre><code class="lang-SQL">select * from &quot;cities&quot;
</code></pre>
<pre><code class="lang-js">knex(&#39;cities&#39;)
</code></pre>
<h3 id="insert">INSERT</h3>
<pre><code class="lang-SQL">insert into &quot;cities&quot; (&quot;name&quot;) values (&#39;Denver&#39;)
</code></pre>
<pre><code class="lang-js">knex(&#39;cities&#39;).insert({name: &#39;Denver&#39;})
</code></pre>
<hr>
<h3 id="update">UPDATE</h3>
<pre><code class="lang-SQL">update &quot;cities&quot; set &quot;name&quot; = &#39;Chicago&#39; where &quot;id&quot; = 1
</code></pre>
<pre><code class="lang-js">knex(&#39;cities&#39;).where(&#39;id&#39;, 1).update({ name: &#39;Chicago&#39;})
</code></pre>
<h3 id="delete">DELETE</h3>
<pre><code class="lang-SQL">delete from &quot;cities&quot; where &quot;id&quot; = 1
</code></pre>
<pre><code class="lang-js">knex(&#39;cities&#39;).where(&#39;id&#39;, 1).del()
</code></pre>
<hr>
<h1 id="getting-started">Getting Started</h1>
<hr>
<h1 id="note">NOTE</h1>
<ul>
<li>Commands beginning with a <span style="color:red">$</span> should be executed from the command line.</li>
</ul>
<hr>
<h2 id="installing-and-setting-up-knex">Installing and setting up knex</h2>
<pre><code class="lang-sh">$ npm init
$ npm install --save pg knex    #install knex locally
$ npm install knex -g           #install knex cli globally
$ knex init                     #create knexfile.js
</code></pre>
<hr>
<h2 id="knexfile-js">knexfile.js</h2>
<p><code>knex init</code>  creates a new knexfile with some default values. Update the knexfile with the following:</p>
<pre><code class="lang-js">module.exports = {

  development: {
    client: &#39;pg&#39;,
    connection: &#39;postgres://localhost/album-demo&#39;
  },

  production: {
    client: &#39;pg&#39;,
    connection: process.env.DATABASE_URL
  }

};
</code></pre>
<hr>
<h2 id="migrations">Migrations</h2>
<ul>
<li><p>Migrations allow for you to define sets of schema changes that modify a database schema</p>
</li>
<li><p>The migration cli is bundled with the knex global install.</p>
</li>
</ul>
<hr>
<h2 id="knex-migration-tool">knex migration tool</h2>
<p>Create a new migration with the name create_albums</p>
<pre><code class="lang-sh">knex migrate:make create_albums
</code></pre>
<hr>
<h2 id="migrations">migrations</h2>
<ul>
<li>Migrations are how we define and update our database schema. Update the new migration file migrations/CURRENTDATETIME_create_albums.js accordingly:</li>
</ul>
<pre><code class="lang-js">exports.up = function(knex, Promise) {
  return knex.schema.createTable(&#39;albums&#39;, function(table){
    table.increments();
    table.string(&#39;artist&#39;);
    table.string(&#39;name&#39;);
    table.string(&#39;genre&#39;);
    table.integer(&#39;stars&#39;);
    table.boolean(&#39;explicit&#39;);
  })
};

exports.down = function(knex, Promise) {
  return knex.schema.dropTable(&#39;albums&#39;);
};
</code></pre>
<hr>
<h2 id="create-the-database">Create the database</h2>
<pre><code class="lang-sh">$ createdb &quot;album-demo&quot;
</code></pre>
<h2 id="run-the-latest-migrations-using-the-development-connection-string">Run the latest migrations using the development connection string</h2>
<pre><code class="lang-sh">$ knex migrate:latest --env development
</code></pre>
<hr>
<h2 id="initialize-knex-only-once">Initialize knex only once</h2>
<ul>
<li>Initializing the library should normally only ever happen once in your application</li>
<li>This creates a connection pool for the current database</li>
<li>You should use the instance returned from the initialize call throughout your library.</li>
</ul>
<hr>
<h2 id="establishing-a-connection">Establishing a connection</h2>
<ul>
<li><p>Create a folder called db</p>
</li>
<li><p>Inside the db folder create a new file knex.js with the following contents:</p>
</li>
</ul>
<pre><code class="lang-js">var environment = process.env.NODE_ENV || &#39;development&#39;;
var config = require(&#39;../knexfile.js&#39;)[environment];
module.exports = require(&#39;knex&#39;)(config);
</code></pre>
<ul>
<li>This initializes knex with the connection information obtained from the configuration in knexfile.js for the current environment</li>
</ul>
<hr>
<h2 id="use-the-connection-in-your-routes-file">Use the connection in your routes file</h2>
<ul>
<li><p>Create a new file in the routes folder called albums.js</p>
</li>
<li><p>Require the knex.js file you created</p>
</li>
<li><p>Create a function Albums that returns a new knex query builder for the albums table</p>
</li>
</ul>
<pre><code class="lang-js">var knex = require(&#39;../db/knex&#39;);
function Albums() {
  return knex(&#39;albums&#39;);
}
</code></pre>
<hr>
<h2 id="knex-query-builder">Knex Query Builder</h2>
<ul>
<li>The heart of the library, the knex query builder is the interface used for building and executing standard SQL queries.</li>
</ul>
<pre><code class="lang-js">knex(&#39;tableName&#39;)
knex.[methodName]
</code></pre>
<ul>
<li><p>The query builder starts off either by specifying a tableName you wish to query against, or by calling any method directly on the knex object.</p>
</li>
<li><p>This kicks off a chain, with which you can call additional query builder methods as needed to construct the query, eventually calling any of the interface methods</p>
</li>
<li><p>Interface methods include:  convert toString, or execute the query with a promise, callback, or stream.</p>
</li>
</ul>
<hr>
<h2 id="knex-query-builder-docs">knex query builder docs</h2>
<p><a href="http://knexjs.org/#Builder">http://knexjs.org/#Builder</a></p>
<hr>
<h1 id="crud-with-knex">CRUD with knex</h1>
<p>Add the following routes to albums.js</p>
<hr>
<h2 id="create">Create</h2>
<pre><code class="lang-js">router.post(&#39;/&#39;, function(req, res){

  Albums().insert({
    artist: req.body.artist,
    name: req.body.name,
    genre: req.body.genre,
    stars: req.body.stars,
    explicit: req.body.explicit
  }, &#39;id&#39;).then(function(result){
    res.json(result);
  });

});
</code></pre>
<hr>
<h2 id="read">Read</h2>
<pre><code class="lang-js">router.get(&#39;/&#39;, function(req, res){

  Albums().select().then(function(result){
    res.json(result);
  });

});
</code></pre>
<pre><code class="lang-js">router.get(&#39;/:id&#39;, function(req, res){

  Albums().where(&#39;id&#39;, req.params.id).first().then(function(result){
    res.json(result);
  });

});
</code></pre>
<hr>
<h2 id="update">Update</h2>
<pre><code class="lang-js">router.put(&#39;/:id&#39;, function(req, res){

  Albums().where(&#39;id&#39;, req.params.id).update({
    stars: req.body.stars
  }).then(function(result){
    res.json(result);
  });

});
</code></pre>
<hr>
<h2 id="delete">Delete</h2>
<pre><code class="lang-js">router.delete(&#39;/:id&#39;, function(req, res){

  Albums().where(&#39;id&#39;, req.params.id).del().then(function(result){
    res.json(result);
  });

});
</code></pre>
<hr>
<h2 id="resources">Resources</h2>
<ul>
<li><p><a href="http://knexjs.org/">knex.js website and documentation</a></p>
</li>
<li><p><a href="http://michaelavila.com/knex-querylab/">knex query lab</a></p>
</li>
<li><p><a href="https://github.com/gSchool/sql-to-knex-assignment">SQL to knex exercise</a></p>
</li>
</ul>

        
      </div>

      
      <div class="tab-pane" id="tab-mastery">
        
<br/><br/>
<div id='student-mastery'></div>
<script type='text/javascript'>
  var StudentMastery = React.createFactory(StudentMastery);
  var studentMastery = new StudentMastery({
    successCriteria: [{"id":10368,"assessing_questions":[],"assessing_question_answers":{},"name":"Build CRUD apps in Express","score":"-","comments":""},{"id":10380,"assessing_questions":[],"assessing_question_answers":{},"name":"Access data using an ORM / Knex","score":"-","comments":""}],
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
    exercisesUrl: '/proxy?path=/api/v1/cohorts/67/articles/' + 2572 + '/exercises'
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
    successCriteria: [{"id":10368,"assessing_questions":[],"assessing_question_answers":{},"name":"Build CRUD apps in Express","score":"-","comments":""},{"id":10380,"assessing_questions":[],"assessing_question_answers":{},"name":"Access data using an ORM / Knex","score":"-","comments":""}],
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
    actionUrl: "/proxy?path=/api/v1/articles/2572/notes",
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
