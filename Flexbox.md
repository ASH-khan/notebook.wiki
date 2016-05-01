<html>
  <head>
    <title>Flexbox - Workbook</title>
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
      <h2>Flexbox</h2>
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
        
          <h1 id="flexbox">Flexbox</h1>
<h2 id="what-is-it-">What is it?</h2>
<p>Flexbox Layout is a way to position HTML elements. It was developed and designed to solve most if not all of the layout issues we commonly come across as web developers.</p>
<p>First, scan around <a href="https://css-tricks.com/snippets/css/a-guide-to-flexbox/">this cheatsheet</a> and check out what sort of things you can control with <code>flexbox</code>.</p>
<h2 id="turn-on-flexbox-layout-mode">Turn on flexbox layout mode</h2>
<p>In your CSS, select an element and add <code>display: flex;</code>. Done!</p>
<p>Of course, the real fun comes in all the extra properties you will configure to get it to do specific layouts. :)</p>
<h2 id="layouts-it-makes-easy">Layouts it Makes Easy</h2>
<h3 id="holy-grail">Holy Grail</h3>
<p>This layout is so popular it has its own <a href="https://en.wikipedia.org/wiki/Holy_Grail_(web_design">wikipedia page</a>)! It is known as a difficult layout to achieve on the web. That is, until flexbox comes around and solves it. ;)</p>
<p><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/ad/HolyGrail.svg/990px-HolyGrail.svg.png" alt="Example of Holy Grail Layout"></p>
<p>First, setup your HTML:</p>
<pre><code class="lang-html">&lt;body class=&quot;HolyGrail&quot;&gt;
  &lt;header&gt;All clouds up here&lt;/header&gt;
  &lt;div class=&quot;HolyGrail-body&quot;&gt;
    &lt;main class=&quot;HolyGrail-content&quot;&gt;Read me!&lt;/main&gt;
    &lt;nav class=&quot;HolyGrail-nav&quot;&gt;Where to go?&lt;/nav&gt;
    &lt;aside class=&quot;HolyGrail-ads&quot;&gt;Buy me!&lt;/aside&gt;
  &lt;/div&gt;
  &lt;footer&gt;My feet smell bad&lt;/footer&gt;
&lt;/body&gt;
</code></pre>
<p>Then let&#39;s turn on flexbox:</p>
<pre><code class="lang-css">.HolyGrail {
  display: flex;
}
</code></pre>
<p>Then, let&#39;s make it a column direction so the items flow downwards and tell it to take up at least the size of the entire viewport:</p>
<pre><code class="lang-css">.HolyGrail {
  display: flex;
  min-height: 100vh;
  flex-direction: column;
}
</code></pre>
<p>Tell the middle item to take up all the remaining space:</p>
<pre><code class="lang-css">.HolyGrail-body {
  flex: 1;
}
</code></pre>
<p>The middle item of this flexbox is actually going to be its own flexbox so we can flex the <code>nav</code>, <code>content</code>, and <code>aside</code> separately:</p>
<pre><code class="lang-css">.HolyGrail-body {
  display: flex;
  flex: 1;
}
</code></pre>
<p>Now let&#39;s tell our body flexbox items how to behave. We are going to reorganize them with <code>order</code> to keep HTML semantics. And get them to grow and shrink based on the viewport width differently with <code>flex</code>:</p>
<pre><code class="lang-css">.HolyGrail-content {
  flex: 1;
}

.HolyGrail-nav, .HolyGrail-ads {
  /* 12em is the width of the columns */
  flex: 0 0 12em;
}

.HolyGrail-nav {
  /* put the nav on the left */
  order: -1;
}
</code></pre>
<p>And now you have a Holy Grail layout using flexbox!</p>
<p><a href="http://codepen.io/dannyfritz/pen/ojQmbN?editors=110">codepen</a></p>
<h3 id="grid">Grid</h3>
<p>This layout has been solved by every CSS framework out there. Bootstrap offers a grid system. These layouts are super common. Fortunately, flexbox solves grid layout and ditches many of the trade-offs.</p>
<p><img src="http://i.imgur.com/rI4flkv.png" alt="Example of Grid Layout"></p>
<p>We&#39;re going to make a 3 based grid system using flexbox.</p>
<p>First let&#39;s layout our HTML:</p>
<pre><code class="lang-html">&lt;div class=&quot;Grid&quot;&gt;
  &lt;div class=&quot;Grid-cell Grid-1-3&quot;&gt;1/3 of the width&lt;/div&gt;
  &lt;div class=&quot;Grid-cell Grid-2-3&quot;&gt;2/3 of the width&lt;/div&gt;
  &lt;div class=&quot;Grid-cell&quot;&gt;All of the width&lt;/div&gt;
  &lt;div class=&quot;Grid-cell Grid-3-3&quot;&gt;All of the width&lt;/div&gt;
&lt;/div&gt;
</code></pre>
<p>Let&#39;s make the <code>.Grid</code> class a flexbox layout and tell it to wrap when it gets to wide:</p>
<pre><code class="lang-css">.Grid {
  display: flex;
  flex-wrap: wrap;
}
</code></pre>
<p>And by default let&#39;s tell the grid cells to take up an equal remaining portion of the space:</p>
<pre><code class="lang-css">.Grid-cell {
  flex: 0 0 100%;
}
</code></pre>
<p>Now let&#39;s configure the different size cells we&#39;ll provide:</p>
<pre><code class="lang-css">.Grid-cell.Grid-1-3 {
  flex: 0 0 calc(100%/3);
}
.Grid-cell.Grid-2-3 {
  flex: 0 0 calc(200%/3);
}
.Grid-cell.Grid-3-3 {
  flex: 0 0 100%;
}
</code></pre>
<p>And with that we have a working 3-based grid system with flexbox! Woot! :)</p>
<p><a href="http://codepen.io/dannyfritz/pen/epQxBb?editors=110">codepen</a></p>
<h3 id="vertical-and-horizontal-alignment">Vertical and Horizontal Alignment</h3>
<p>It doesn&#39;t take long before you run into a situation where you are trying to <a href="https://css-tricks.com/centering-css-complete-guide/">vertically align something in CSS</a>. And it doesn&#39;t take long before you pull your hair out. Fortunately, flexbox solves vertical alignment and also ditches the trade-offs.</p>
<p><img src="http://i.imgur.com/EyNDDhB.png" alt="Example of Vertical And Horizontal Alignment"></p>
<p>First let&#39;s layout the HTML:</p>
<pre><code class="lang-html">&lt;div class=&quot;centered-container&quot;&gt;
  &lt;div&gt;A random quote&lt;br&gt;for you!&lt;/div&gt;
&lt;/div&gt;
</code></pre>
<p>Turn the <code>.centered-container</code> into a flexbox layout:</p>
<pre><code class="lang-css">.centered-container {
  display: flex;
}
</code></pre>
<p>Now let&#39;s tell <code>.centered-container</code> to center all items vertically and horizontally.</p>
<pre><code class="lang-css">.centered-container {
  display: flex;
  align-items: center;
  justify-content: center;
}
</code></pre>
<p>Wowee zowee that was fast!</p>
<p><a href="http://codepen.io/dannyfritz/pen/MazLEZ?editors=110">codepen</a></p>
<h3 id="flexbox-exercises">Flexbox Exercises</h3>
<ul>
<li><a href="http://flexboxfroggy.com/">Flexbox Froggy</a></li>
<li><a href="https://github.com/gSchool/flexbox-exercises">Exercises Repo</a></li>
</ul>
<h3 id="other-layouts">Other Layouts</h3>
<p>The layouts you can achieve with flexbox are limitless. It makes a lot of previously difficult layouts <a href="https://philipwalton.github.io/solved-by-flexbox/">much simplier</a> and less error prone.</p>
<h2 id="resources">Resources</h2>
<ul>
<li><a href="https://css-tricks.com/snippets/css/a-guide-to-flexbox/">Complete Guide to Flexbox</a></li>
<li><a href="http://chriswrightdesign.com/experiments/flexbox-adventures/#">Flexbox Adventures</a></li>
<li><a href="http://www.smashingmagazine.com/2015/11/flexbox-interfaces-tracks-case-study/">Flexbox Cheatsheet</a></li>
<li><a href="https://scotch.io/tutorials/a-visual-guide-to-css3-flexbox-properties">Visual Guide to Flexbox</a></li>
<li><a href="https://philipwalton.github.io/solved-by-flexbox/">Solved by Flexbox</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/CSS/flex">MDN</a></li>
</ul>

        
      </div>

      
      <div class="tab-pane" id="tab-mastery">
        
<br/><br/>
<div id='student-mastery'></div>
<script type='text/javascript'>
  var StudentMastery = React.createFactory(StudentMastery);
  var studentMastery = new StudentMastery({
    successCriteria: [{"id":10324,"assessing_questions":[],"assessing_question_answers":{},"name":"Use CSS3 and advanced browser tooling to create responsive pages","score":"-","comments":""}],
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
    exercisesUrl: '/api/v1/cohorts/67/articles/' + 2592 + '/exercises'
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
    successCriteria: [{"id":10324,"assessing_questions":[],"assessing_question_answers":{},"name":"Use CSS3 and advanced browser tooling to create responsive pages","score":"-","comments":""}],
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
    actionUrl: "/proxy?path=/api/v1/articles/2592/notes",
    content: contents["contents"]
  });
  ReactDOM.render(note, document.getElementById("submit-note"));
</script>

      </div>
      
    </div>
  </article>
</div>
    </main>
    <footer class="footer-site">
      <div class="container-fluid">
        &copy; 2015 Galvanize, Inc. All Rights Reserved
      </div>
    </footer>
  </body>
</html>
