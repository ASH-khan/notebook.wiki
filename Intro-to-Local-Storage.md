<html>
  <head>
    <title>Intro to LocalStorage - Workbook</title>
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
      <h2>Intro to LocalStorage</h2>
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
        
          <h2 id="materials-setup">Materials / Setup</h2>
<p><strong>Resources:</strong></p>
<ul>
<li><a href="https://html.spec.whatwg.org/multipage/webstorage.html">Web Storage Specification</a>  </li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/API/Storage">Web Storage API</a>  <ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/API/Storage/getItem">Storage Get Item</a>  </li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/API/Storage/setItem">Storage Set Item</a>  </li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/API/Storage/removeItem">Storage Remove Item</a></li>
</ul>
</li>
</ul>
<p><strong>Tools:</strong></p>
<ul>
<li><a href="https://developer.chrome.com/devtools">Chrome Dev Tools</a></li>
</ul>
<h2 id="objectives">Objectives</h2>
<p>Leveraging localStorage object means being able to persist, access, and manipulate data.</p>
<p>You should be able to:</p>
<ul>
<li>Create items in localStorage that store data such as user selections or form data.</li>
<li>Retrieve items from localStorage and use that data to modify the behavior of something on the page.</li>
<li>Remove items from localStorage.</li>
<li>Edit items from localStorage, store mutable items.</li>
<li>Stringify and parse data.</li>
</ul>
<h2 id="key-terms">Key Terms</h2>
<ul>
<li>Persisting data</li>
<li>localObject</li>
<li>Stringifyng</li>
<li>Parsing</li>
</ul>
<h1 id="coursework">Coursework</h1>
<h2 id="introduction-to-local-storage">Introduction to Local Storage</h2>
<p>Local Storage (A.K.A. Web Storage, DOM Storage, HTML5 Storage) gives us web developers the ability to <em>persist</em> information or data from our web app on to our user&#39;s system. Local Storage data is data that is saved on to the user&#39;s device.</p>
<p><strong>Being Persistent</strong></p>
<p>Being able to persist information means that when an application is shutdown (like if the user closes the browser window), any data i.e. form information, user preferences, etc. will still exist, and when the application is opened again, the data from the previous time can also be accessed.</p>
<p>By contrast, information that is not persisted will be destroyed when the user closes the application.  Suppose a web application let&#39;s a user choose a background color other than the default white for the page they are visiting.  When the user shuts down their web browser and later goes back to the same page, the page&#39;s background color will be the default white if the selected color information was not persisted somewhere.  </p>
<p><strong>The <code>localStorage</code> Object</strong></p>
<p>To take advantage of Local Storage, we access what is called the <code>localStorage</code> object.  It allows you to store data locally into the browser via <code>Storage</code> objects. LocalStorage stores data that is essential from page to page, request to request, howevever, <code>localStorage</code> can only be accessed on the client side. Additionally, <code>localStorage</code> can store up to 5MB of data, and only gets cleared through JavaScript or manually clearing through the browser.</p>
<p>As a general rule, it is not a great idea to store sensitive data into <code>localStorage</code>. Even though <code>localStorage</code> is <em>not</em> sent with every request, and is instead sent only when asked for, storing sensitive data is usually better left to encrypted Cookies.</p>
<p>Read the following article to get an idea of <em>when</em> and <em>where</em> <code>localStorage</code> is used: <a href="https://css-tricks.com/localstorage-examples/">https://css-tricks.com/localstorage-examples/</a></p>
<h3 id="using-localstorage">Using localStorage</h3>
<p>With localStorage you can add, remove, edit, and retrieve whatever information you like from your app all on to the user&#39;s system.  You use the localStorage object in your client-side javascript code much like a regular JavaScript object.  Data is stored as key-value pairs.  Unlike regular javascript objects however, each value is automatically converted to a string and is returned to us as a string as well.  That means any values that are numbers or anything other than strings will need to be converted back to its original data type.</p>
<p><strong>Accessing localStorage</strong></p>
<p>Local Storage can be accessed by calling <code>window.localStorage</code> or just <code>localStorage</code> on the client-side javascript.  If your localStorage is empty, it will return <code>Storage {}</code>.  Otherwise you&#39;ll see the entire localStorage object with all of the key-value pairs inside.  </p>
<p><img src="https://i.gyazo.com/b0d46dfea15ba66cfe5cd635ef5b1cd2.png" alt=""></p>
<p><strong>Setting Data</strong></p>
<p>You can set values two ways, using <code>localStorage.key = value</code>, or <code>localStorage.setItem(key,value)</code>.  They are nearly identical, however using <code>setItem</code> fires off a storage event if something is changed.  This can be useful if you want to keep track of when the data is changed.</p>
<p><a href="https://gyazo.com/b1c5de1e678947b89aadddc51179cf26"><img src="https://i.gyazo.com/b1c5de1e678947b89aadddc51179cf26.png" alt="https://gyazo.com/b1c5de1e678947b89aadddc51179cf26"></a></p>
<p>Both of the above methods will create the keys &quot;backpack&quot; and &quot;pen&quot; respectively.</p>
<p><strong>Accesing Key Values</strong></p>
<p>Specific values can be accessed with either <code>localStorage.someKey</code> or <code>localStorage.getItem(someKey)</code>.  As with using setItem(), the difference in using getItem is that a storage event will also be fired if there is a change in data.  Also notice that all values that are returned from local storage are strings.  </p>
<p><a href="https://gyazo.com/9650165b836d9391f4a90abf90b85882"><img src="https://i.gyazo.com/9650165b836d9391f4a90abf90b85882.png" alt="https://gyazo.com/9650165b836d9391f4a90abf90b85882"></a></p>
<p><strong>Removing Key-Values</strong></p>
<p>In order to remove data from localStorage, use <code>localStorage.removeItem(key)</code></p>
<p><a href="https://gyazo.com/174fc9f167251bcb8a85ce3a964816e7"><img src="https://i.gyazo.com/174fc9f167251bcb8a85ce3a964816e7.png" alt="https://gyazo.com/174fc9f167251bcb8a85ce3a964816e7"></a></p>
<p><strong>Editing/Updating Values</strong></p>
<p>To edit or update localStorage information, you&#39;ll need to save a copy of the existing value somewhere.  This is because localStorage only lets you completely replace values.  It is just like updating values in a typical JavaScript object.  </p>
<p>Let&#39;s say we want to update the pen in our local storage to have &quot;Super&quot; at the end of it.</p>
<p><a href="https://gyazo.com/c8c69a9073423c02c1cc21bac19bec9f"><img src="https://i.gyazo.com/c8c69a9073423c02c1cc21bac19bec9f.png" alt="https://gyazo.com/c8c69a9073423c02c1cc21bac19bec9f"></a></p>
<h2 id="walkthrough-exercise-background-preferences">Walkthrough Exercise: Background Preferences</h2>
<p>Let&#39;s make a simple page that stores the users preference for a web page background color for each day of the week.  A user should be able to visit the site, enter a hex color for each day of the week, and the page&#39;s background color should reflect that input.  Furthermore, when the user closes the browser and revists the page, the background color should still be the same as the colors that were previously entered, and NOT the default blank color.</p>
<p><strong><a href="https://github.com/gSchool/localstorage-walkthrough/tree/exercise">(CLONE ME) Walkthrough Exercise Repo</a>
</strong> using this git command: <code>git clone git@github.com:gSchool/localstorage-walkthrough.git -b exercise</code></p>
<p><a href="https://gyazo.com/fad0401a938c959594f362bdd114715f"><img src="https://i.gyazo.com/fad0401a938c959594f362bdd114715f.png" alt="https://gyazo.com/fad0401a938c959594f362bdd114715f"></a></p>
<h3 id="reading">Reading</h3>
<p><a href="http://diveintohtml5.info/storage.html">Diving in To Local Storage</a>
(<em>Using Local Storage, solid examples in javascript:</em>)</p>

        
      </div>

      
      <div class="tab-pane" id="tab-mastery">
        
<br/><br/>
<div id='student-mastery'></div>
<script type='text/javascript'>
  var StudentMastery = React.createFactory(StudentMastery);
  var studentMastery = new StudentMastery({
    successCriteria: [{"id":10340,"assessing_questions":[],"assessing_question_answers":{},"name":"Store program state Client-side with localStorage","score":"-","comments":""}],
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
    exercisesUrl: '/api/v1/cohorts/67/articles/' + 2614 + '/exercises'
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
    successCriteria: [{"id":10340,"assessing_questions":[],"assessing_question_answers":{},"name":"Store program state Client-side with localStorage","score":"-","comments":""}],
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
    actionUrl: "/proxy?path=/api/v1/articles/2614/notes",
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
