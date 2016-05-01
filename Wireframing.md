<html>
  <head>
    <title>Wireframing - Workbook</title>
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
      <h2>Wireframing</h2>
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
<li>Explain the difference between a wireframe and a mockup</li>
<li>Create simple wireframes as part of project planning process</li>
</ul>
<h2 id="how-to-read-a-wireframe">How To Read a Wireframe</h2>
<p><a href="http://blog.fuzzymath.com/wp-content/uploads/2011/07/Fuzzy-Math-How-to-read-a-wireframe.pdf">How To Read a Wireframe</a></p>
<h2 id="exercise">Exercise</h2>
<ul>
<li>Create 10 sketches</li>
<li>Pick 2 to make into wireframes</li>
<li>For those write a content inventory &amp; hierarchy</li>
<li>Then create wireframes on grid</li>
</ul>
<h2 id="resources">Resources</h2>
<p><a href="https://developer.yahoo.com/ypatterns/">Yahoo Design Library</a></p>

        
      </div>

      
      <div class="tab-pane" id="tab-mastery">
        
<br/><br/>
<div id='student-mastery'></div>
<script type='text/javascript'>
  var StudentMastery = React.createFactory(StudentMastery);
  var studentMastery = new StudentMastery({
    successCriteria: [{"id":10356,"assessing_questions":[],"assessing_question_answers":{},"name":"Create and implement responsive/adaptive designs","score":"-","comments":""},{"id":10354,"assessing_questions":[],"assessing_question_answers":{},"name":"Create and apply style guides to an application","score":"-","comments":""},{"id":10355,"assessing_questions":[],"assessing_question_answers":{},"name":"Design applications from content inventories using wireframes","score":"-","comments":""}],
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
    exercisesUrl: '/api/v1/cohorts/67/articles/' + 2633 + '/exercises'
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
    successCriteria: [{"id":10356,"assessing_questions":[],"assessing_question_answers":{},"name":"Create and implement responsive/adaptive designs","score":"-","comments":""},{"id":10354,"assessing_questions":[],"assessing_question_answers":{},"name":"Create and apply style guides to an application","score":"-","comments":""},{"id":10355,"assessing_questions":[],"assessing_question_answers":{},"name":"Design applications from content inventories using wireframes","score":"-","comments":""}],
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
    actionUrl: "/proxy?path=/api/v1/articles/2633/notes",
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
