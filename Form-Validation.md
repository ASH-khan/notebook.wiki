<html>
  <head>
    <title>HTML / JS Form Validation - Workbook</title>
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
      <h2>HTML / JS Form Validation</h2>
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
        
          <h1 id="html-and-js-form-validation">HTML and JS Form Validation</h1>
<h3 id="entry-ticket">Entry Ticket</h3>
<p>In order to start this Learning Experience, you need to be able to:</p>
<ul>
<li>Write HTML Forms<ul>
<li>Use <code>input</code> tags</li>
<li>Specify a <code>type</code> on an input tag</li>
<li>Use a submit button and a <code>form</code> tag to submit your values to another page</li>
</ul>
</li>
<li>Select form elements with Javascript (vanilla or jQuery)</li>
<li>Access properties on an object and manipulate them</li>
<li>Create new DOM elements with Javascript (vanilla or jQuery)</li>
</ul>
<h3 id="objectives">Objectives</h3>
<p>Bt the end of this Learning Experience you should be able to:</p>
<ul>
<li>Use HTML5 input types as a first-line validation technique</li>
<li>Use other HTML5 techniques to validate input</li>
<li>Read the values from your form with JS</li>
<li>Check the values you&#39;ve read with JS to make sure they are what they need to be</li>
<li>Listen to form events like submit, and show errors</li>
<li>Program defensively against faulty form input</li>
</ul>
<h3 id="key-terms">Key Terms</h3>
<ul>
<li>Default Action</li>
<li>Input Value</li>
<li>Event Handler</li>
</ul>
<h3 id="why-">Why?</h3>
<p>As a web developer, you will spend just an obscene amount of time working on HTML forms. Form validation is a large part of what is project-specific, and dependent on what&#39;s called &quot;business logic&quot;. Because it varies from project to project, what gets validated and how, according to what needs, is something that&#39;s always being tweaked, prodded and updated. 9 times out of 10 when you collect information from a user, it&#39;s going to be from a form, and you want the user to have a nice experience.</p>
<p>We&#39;re also validating our form input because our programs can&#39;t work without proper inputs. Writing simple programs up until this point means only one person has been using your program: you. In the future, this won&#39;t be the case- sometimes forms are confusing if you don&#39;t know how they work in advance. Your users will often make mistakes, and will often need to be corrected in an expedient way that encourages the user to continue interacting with the form. </p>
<p>So what do we do to ensure we get good input for our programs? </p>
<h2 id="form-validation">Form Validation</h2>
<h3 id="html5-validation">HTML5 Validation</h3>
<p>First, we need to make it easy for humans with good intentions to use our interface. We can use a number of HTML5 capabilities to do this, such as tabindex, input types, and patterns.</p>
<p><em>(Required)</em> <a href="http://diveintohtml5.info/forms.html">Read this article about HTML5 Forms</a>, focus specifically on input types and <a href="http://diveintohtml5.info/forms.html#validation">validation</a>.</p>
<p>After that, given the form below, change it to use HTML5 form validation techniques.
Make sure:</p>
<ul>
<li>Email fields are type=&quot;email&quot;</li>
<li>numerical fields are type=&quot;number&quot;, one that makes sense</li>
<li>Required fields have the <code>required</code> attribute (with no =&quot;true&quot;- check the documentation)</li>
<li>Set the <code>tabindex</code> property on each form element</li>
</ul>
<pre><code class="lang-html">&lt;form&gt;
    &lt;label&gt;Name (required)&lt;/label&gt;
    &lt;input type=&quot;text&quot; name=&quot;name&quot;&gt;
    &lt;label&gt;Email (required)&lt;/label&gt;
    &lt;input type=&quot;text&quot; name=&quot;email&quot;&gt;
    &lt;label&gt;Age (required, must be older than 13)&lt;/label&gt;
    &lt;input type=&quot;text&quot; name=&quot;age&quot;&gt; 

    &lt;label&gt;Number of siblings&lt;/label&gt;
    &lt;input type=&quot;text&quot; name=&quot;siblings&quot;&gt;

    &lt;label&gt;Number of rooms in your house&lt;/label&gt;
    &lt;input type=&quot;text&quot; name=&quot;rooms&quot;&gt;

    &lt;label&gt;Blog url&lt;/label&gt;
    &lt;input type=&quot;text&quot; name=&quot;blog&quot;&gt;

    &lt;label&gt;Twitter Username&lt;/label&gt;
    &lt;input type=&quot;text&quot; name=&quot;twitter&quot;&gt;
    &lt;input type=&quot;submit&quot;&gt;
&lt;/form&gt;
</code></pre>
<p><strong><em>Bonus</em></strong> If you know regex, use the <code>pattern</code> property to ensure users include an @ sign in front of their twitter username.</p>
<h3 id="js-validation">JS Validation</h3>
<p>Now that we&#39;ve done some validation with HTML5, it&#39;s time to use JS to finish up the job.</p>
<h4 id="accessing-values">Accessing values</h4>
<p>Not every form can be checked with a simple &quot;type&quot; field. Also, <a href="http://caniuse.com/#search=type%3D">not every browser</a> can use every type. So, we need to do some validation using jQuery.</p>
<p>There are a number of validation libraries that we can use, that will allow us to validate our forms using code someone else has written. Rather than doing that, however, we need to understand how these libraries go about doing what they do, which we&#39;ll do by doing some implementation. </p>
<p>First, let&#39;s look at how to go about getting the values of the form:</p>
<p><strong>Get the value of an <code>input</code> element</strong></p>
<p>Given: <code>&lt;input type=&quot;phone&quot; name=&quot;phone&quot; id=&quot;phone&quot;&gt;</code></p>
<pre><code class="lang-javascript">//jQuery
var phoneValue = $(&quot;#phone&quot;).val();
//Vanilla
var phoneValue = document.getElementById(&quot;phone&quot;).
</code></pre>
<p>Using either of these techniques, we can access the current value of any <code>input</code> element. This also works for <code>textarea</code> elements as well. </p>
<p>Take a look at the code below for how to access other kinds of form input through <strong>vanilla javascript</strong>.</p>
<pre><code class="lang-javascript">var form = document.querySelector(&#39;#some-form&#39;);
var input = document.querySelector(&#39;#some-input&#39;);

document.forms; // Get all forms on a page
form.elements; // Get all form elements
input.type.toLowerCase(); // Get input type (radio, checkbox, text, etc.)
input.value; // Get input value
input.name; // Get input name
input.checked; // Get the checked status of a checkbox or radio button
input.disabled; // Get input disabled status
</code></pre>
<p><a href="http://gomakethings.com/ditching-jquery/#working-with-forms">source: gomakestuff</a></p>
<p><strong>jQuery Version</strong></p>
<pre><code class="lang-javascript">var form = $(&#39;#some-form&#39;);
var input = $(&#39;#some-input&#39;);

input.val(); // Get input value
input.getAttr(&quot;name&quot;); // Get input name
input[0].checked; // Get the checked status of a checkbox or radio button
input[0].disabled; // Get input disabled status
</code></pre>
<p><a href="https://jsperf.com/prop-vs-ischecked/5">(why we&#39;re using .checked)</a></p>
<h4 id="when-to-access-values">When to access values</h4>
<p>Now that we know how to access values, we need to know when to access them. If we were to use the above code when the page loads, we would only see blank or placeholder values. Why? Because we need to wait to check these until the user tries to submit the form, or until the user is done filling out the field.</p>
<p><strong>.on(&quot;submit&quot;)</strong>  </p>
<p>In order to check the form when the user hits the &quot;I&#39;m finished filling out this form button&quot;, we need to listen for the &quot;submit&quot; action on the form. <em>Remember, we need to select the form, not the submit button.</em> This is for when you want to validate the entire form at once.</p>
<pre><code class="lang-javascript">$(&quot;#myForm&quot;).on(&quot;submit&quot;, function(){
    // do entire form validation here
})
</code></pre>
<p><strong>.on(&quot;blur&quot;)</strong>  </p>
<p>If we want to check a field as soon as a user is done typing, we can listen to the &quot;blur&quot; event. The blur event fires as soon as a field loses focus.</p>
<pre><code class="lang-javascript">$(&quot;#myInput&quot;).on(&quot;blur&quot;, function(){
    // do single input validation here
})
</code></pre>
<h4 id="what-do-i-do-if-there-s-an-error-">What do I do if there&#39;s an error?</h4>
<p>A typical pattern is to display either next to the incorrectly filled out element, or a the top of the form, a new DOM element that lists the error in question. Try to be descriptive, tell the user what they did wrong- did they miss filling out the field, or did they just forget to put dashes in their phone number? </p>
<p>When you bind an event handler to something that has a <em>default action</em>, the handler will fire and then the default action will happen. A default action is something like a form&#39;s submission to the location that&#39;s in the action property, or the navigation that happens when you click a link. In order to render errors, you have to stop the default action. One way is to use <code>event.preventDefault();</code>, but simply calling <code>return false</code> from within a jQuery event handler will stop the default event from occuring. </p>
<pre><code class="lang-javascript">$(&quot;#myForm&quot;).on(&quot;submit&quot;, function(){

    if (some_error_condition) {

        var errDiv = $(&#39;&lt;div class=&quot;error&quot;&gt;Please fix your phone number&lt;/div&gt;&#39;)

        $(&quot;#myForm&quot;).append(errDiv);

        return false; // This tells the submission not to happen
    }
})
</code></pre>
<h3 id="exercise">Exercise</h3>
<p>This should take you about 1.5 hours to complete.  </p>
<p><a href="https://github.com/gSchool/form_validation/blob/master/README.md">https://github.com/gSchool/form_validation/blob/master/README.md</a></p>
<h2 id="reflect">Reflect</h2>
<p>Let&#39;s reflect on what we&#39;ve learned.</p>
<h3 id="self-assessment">Self-Assessment</h3>
<p>How’d you do? Go back to the &quot;Objectives&quot; section. Go through each one and ask yourself:</p>
<ul>
<li>Have I completed this objective?</li>
<li>What concrete evidence do I have that I&#39;ve completed the objective?</li>
</ul>
<p>Rate yourself 1 through 4 for each objective in terms of competence (4 being the highest). If you rate yourself a 2 or below, please notify an instructor for additional help.</p>
<p>If you haven&#39;t completed an objective, or you can&#39;t define a term, take a few minutes to try to fill in any gaps.</p>
<h3 id="questions">Questions</h3>
<ul>
<li>Why do we need to do form validation inside an event listener?</li>
<li>What is a better experience for the user- using the <code>required</code> attribute, or using JS to ensure all required fields are checked?</li>
<li>Why might browser validation not be enough?</li>
<li>What would happen if someone used console Javascript to submit their form, bypassing your validation?</li>
</ul>

        
      </div>

      
      <div class="tab-pane" id="tab-mastery">
        
<br/><br/>
<div id='student-mastery'></div>
<script type='text/javascript'>
  var StudentMastery = React.createFactory(StudentMastery);
  var studentMastery = new StudentMastery({
    successCriteria: [{"id":10318,"assessing_questions":[],"assessing_question_answers":{},"name":"Build HTML Forms and Controls","score":"-","comments":""}],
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
    exercisesUrl: '/api/v1/cohorts/67/articles/' + 2627 + '/exercises'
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
    successCriteria: [{"id":10318,"assessing_questions":[],"assessing_question_answers":{},"name":"Build HTML Forms and Controls","score":"-","comments":""}],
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
    actionUrl: "/proxy?path=/api/v1/articles/2627/notes",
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
        &copy; 2015 Ishi Notes
      </div>
    </footer>
  </body>
</html>
