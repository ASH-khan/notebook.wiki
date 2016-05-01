<html>
  <head>
    <title>Deploying Static Sites - Workbook</title>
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
      <h2>Deploying Static Sites</h2>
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
        
          <h1 id="deploying-static-sites">Deploying Static Sites</h1>
<p>========================</p>
<p><a href="https://docs.google.com/presentation/d/1RSTWGJ0UB9ediyX4x5gPvK_t-7kSxcpQklMpE6AZRXE/edit?usp=sharing">Deployment Slides</a></p>
<h2 id="objectives">Objectives</h2>
<ul>
<li>Describe the differences between a static and dynamic web site.</li>
<li>Use Firebase Command Line Tools to deploy web sites</li>
</ul>
<h2 id="content">Content</h2>
<h3 id="static-vs-dynamic">Static vs Dynamic</h3>
<p>Static sites are defined as web sites served using fixed, static assets. The HTML, CSS, JavaScript, images, and the rest of the browser resources used to store the site can safely be cached, saved, etc. There is no dynamic function needed to create those assets.</p>
<p>On the other hand, a dynamic site may have assets that have been generated on a server. This could involve a server side language or database.</p>
<p>Static sites are often faster for browsers to load because all parts of the site can safely be cached and reused for future requests.</p>
<h3 id="firebase">Firebase</h3>
<p>Firebase is a web host and api service for the creation of real-time applications. They have a series of command line tools and apis to integrate with common, real-time application environments such as Javascript in the Browser (Angular), iOS, and Android.</p>
<p>We are using Firebase because it is simple to set up a deploy a new site.</p>
<h4 id="one-time-setup">One-time setup</h4>
<p>Sign up for a free Firebase account at <a href="https://www.firebase.com/login/">their website</a>. Note that if you don&#39;t have a google account, you can still sign up by clicking the link below the sign-in box.</p>
<p>Then install the Firebase Command Line tools by running <code>npm install -g firebase-tools</code></p>
<blockquote>
<p>Note if Node.js is not installed, you&#39;ll need to do that first by running <code>brew install node</code></p>
</blockquote>
<p>After the command line tools are installed, you&#39;ll need to authorize your computer to have access to your Firebase account. Do this by running <code>firebase login</code>, which will open an authorization link in your browser. Click the link and you&#39;re good to go.</p>
<h4 id="app-setup">App Setup</h4>
<p>First create a new app instance on Firebase via their account manager. (Note that you should be able to create a new app instance using the command line tools but this was not working at time of writing.) Then, in your terminal, <code>cd</code> to the directory of the static site you&#39;d like to connect to the app instance. Once there, run <code>firebase init</code>. Following the prompts will create a <code>firebase.json</code> file in the current directory that is used by the firebase command line tools to connect the current project directory with the application instance on Firebase.</p>
<h4 id="app-deployment">App Deployment</h4>
<p>Now the only thing you need to do any time you want to deploy changes to your website is <code>cd</code> into your app&#39;s directory and run <code>firebase deploy</code>. It&#39;s that simple. Now you can share your newest creation with the world.</p>
<h4 id="resources">Resources</h4>
<ul>
<li><a href="https://www.firebase.com/docs/hosting/">Firebase Hosting Docs</a></li>
</ul>
<hr>
<h3 id="alternate-static-hosts">Alternate Static Hosts</h3>
<ul>
<li><a href="https://pages.github.com/">Github Pages</a></li>
<li><a href="https://aws.amazon.com/s3/">Amazon S3</a></li>
<li><a href="http://neocities.org/">Neocities</a></li>
</ul>

        
      </div>

      
      <div class="tab-pane" id="tab-mastery">
        
<br/><br/>
<div id='student-mastery'></div>
<script type='text/javascript'>
  var StudentMastery = React.createFactory(StudentMastery);
  var studentMastery = new StudentMastery({
    successCriteria: [{"id":10383,"assessing_questions":[],"assessing_question_answers":{},"name":"Deploy to static hosting sites and explain the function and purpose of static hosting","score":"-","comments":""}],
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
    exercisesUrl: '/api/v1/cohorts/67/articles/' + 2635 + '/exercises'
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
    successCriteria: [{"id":10383,"assessing_questions":[],"assessing_question_answers":{},"name":"Deploy to static hosting sites and explain the function and purpose of static hosting","score":"-","comments":""}],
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
    actionUrl: "/proxy?path=/api/v1/articles/2635/notes",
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
