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
    </div>    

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
      <h2>Deploying to Heroku</h2>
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
        
          <h2 id="objectives">Objectives</h2>
<ul>
<li>Understand what Heroku is and how it works</li>
<li>Be able to use Heroku logs to debug </li>
<li>Understand what an environment variable is</li>
<li>Be able to use the <code>dotenv</code> core module</li>
<li>Be able to deploy an Node/Express app to Heroku using the CLI</li>
<li>Be able to connect your app to a postgres database on heroku</li>
</ul>
<h2 id="exercise-summary">EXERCISE SUMMARY</h2>
<p>Included in this <a href="https://github.com/gSchool/intro-to-deploying-express-pg-apps-to-heroku">REPO</a> is a CRUD app that uses a local Postgres database. Your mission will be to deploy the included repo to Heroku and connect it to a Heroku provided Postgres database.</p>
<h2 id="what-is-heroku-">What is Heroku?</h2>
<p>Google <code>how does heroku work</code> and click on the <code>https://devcenter.heroku.com</code> link. Read the documentation through <strong>RELEASES</strong> and stop. Then, use the documentation to answer the following questions:</p>
<ol>
<li>What dependency file does Heroku use to deploy your Node.js app?</li>
<li>How does Git relate to Heroku?</li>
<li>How does Heroku associate your repo to its platform?</li>
<li>What is a slug?</li>
<li>What is a dyno?</li>
<li>What is a config variable?</li>
<li>What is a release?</li>
</ol>
<p>Draw a diagram that illustrates how Heroku works and incorporate the above components.</p>
<h2 id="getting-started-with-heroku">Getting Started with Heroku</h2>
<ol>
<li>Sign up for <a href="https://signup.heroku.com/">Heroku</a></li>
<li>Download the Heroku <a href="https://toolbelt.heroku.com/">Toolbelt</a></li>
<li>Login - <code>heroku login</code></li>
</ol>
<h2 id="deploying-to-heroku-from-the-command-line">Deploying to Heroku From the Command Line</h2>
<pre><code class="lang-sh">$ heroku create
</code></pre>
<p>This command sets up your app, with a random name, on Heroku as well as a Git remote called <code>heroku</code>. Alertantively, you can pass in a name as a command line argument to create your own name:</p>
<pre><code class="lang-sh">$ heroku create restaurants-martha
</code></pre>
<p>You can also rename your app by running the command:</p>
<pre><code class="lang-sh">$ heroku apps:rename &lt;name-you-want-to-use-instead&gt;
</code></pre>
<h2 id="-gitignore">.gitignore</h2>
<p>Make sure you have a .gitignore file:</p>
<pre><code>/node_modules
/*.env
</code></pre><p>Now you can deploy using Git:</p>
<pre><code class="lang-sh">$ git add -A
$ git commit -m &quot;prep for deployment&quot;
$ git push heroku master
</code></pre>
<p>Open your Heroku deployed app using:</p>
<pre><code>heroku open
</code></pre><p>Click through the app to confirm that everything is working as it should. Is it broken? If so, how can we gain insight about why the app is broken?</p>
<h2 id="debugging-heroku">Debugging Heroku</h2>
<p>For starters, <em>always</em> confirm that your app is working locally as it should. Then, if all is well locally, continue to debug heroku.</p>
<p>Come up with a theory about why your app might be broken. As quickly as you can, gather evidence to prove or disprove this theory. Repeat this process until your app is fixed.</p>
<p>Since your local server logs and the console won&#39;t be any help for debugging Heroku, where can you go to get more information?</p>
<p>The below command will print out a log of your application&#39;s launch process. Sift through it and look for clues about what&#39;s going wrong. When you spot a line that looks helpful, grab it a throw it into Google to help you decipher the error.</p>
<pre><code>heroku logs
</code></pre><h2 id="connecting-to-a-heroku-hosted-postgres-database">Connecting to a Heroku Hosted Postgres Database</h2>
<p>First, run the below command to see if you have any configured environment variables. It should be empty, but let&#39;s confirm</p>
<pre><code>heroku config
</code></pre><p>Ok, now run the below command to tell Heroku you want to connect a database to this app.</p>
<pre><code>heroku addons:create heroku-postgresql
</code></pre><p>Check your config variables again. What do you see?</p>
<pre><code>heroku config
</code></pre><p>You should see an environment variable called <code>DATABASE_URL</code> with a value that is a very long url to a postgres database.</p>
<p><code>add</code>, <code>commit</code>, <code>git push heroku master</code> and check your app again.</p>
<h2 id="using-the-dotenv-core-module-to-config-environment-variables">Using the <code>dotenv</code> core module to config environment variables</h2>
<p>You&#39;ll need some help getting your app to talk to your environment variables, both locally as well as deployed.</p>
<p>Google <code>npm dotenv</code> and read the docs to help you get up and running with a <code>.env</code> file in your Node.js app.</p>
<ol>
<li>add a <code>.env</code> file to your app</li>
<li>update your database configuration to use environment variables</li>
</ol>
<pre><code>process.env.DATABASE_URL || &#39;postgres://localhost/library&#39;
</code></pre><p><code>add</code>, <code>commit</code>, <code>git push heroku master</code> and check your app again. OR if you think it is still broken, what other steps might still need to be taken for your app to work on Heroku?</p>
<h2 id="getting-into-your-heroku-database">Getting into your Heroku database</h2>
<pre><code>heroku pg:psql
</code></pre><p>This drops you into your Heroku database. You can execute raw <code>sql</code> here just as you do for your local database.</p>
<p>Continue the debugging process until you&#39;re app is up and running as it should.</p>
<h2 id="next-steps">Next Steps</h2>
<p>Once you&#39;ve got this app up and running on Heroku, deploy another CRUD app of your choosing and add the url to your README.  </p>
<p>Happy coding!</p>

        
      </div>

      
      <div class="tab-pane" id="tab-mastery">
        
<br/><br/>
<div id='student-mastery'></div>
<script type='text/javascript'>
  var StudentMastery = React.createFactory(StudentMastery);
  var studentMastery = new StudentMastery({
    successCriteria: [{"id":10386,"assessing_questions":[],"assessing_question_answers":{},"name":"Deploy to Heroku (a PaaS Provider)","score":"-","comments":""},{"id":10382,"assessing_questions":[],"assessing_question_answers":{},"name":"Explain the function and purpose environment variables and use them in their projects","score":"-","comments":""}],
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
    exercisesUrl: '/proxy?path=/api/v1/cohorts/67/articles/' + 2583 + '/exercises'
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
    successCriteria: [{"id":10386,"assessing_questions":[],"assessing_question_answers":{},"name":"Deploy to Heroku (a PaaS Provider)","score":"-","comments":""},{"id":10382,"assessing_questions":[],"assessing_question_answers":{},"name":"Explain the function and purpose environment variables and use them in their projects","score":"-","comments":""}],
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
    actionUrl: "/proxy?path=/api/v1/articles/2583/notes",
    content: contents["contents"]
  });
  ReactDOM.render(note, document.getElementById("submit-note"));
</script>
        
</html>
