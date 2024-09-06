This is a guide on how to set up a LetsChat instance, this guide is not complex and won't cover everything but it does cover the basics.

1. Download the latest <a href="https://github.com/Project-LetsChat/LetsChat/releases/">release</a>.

2. Open it in your text editor of choice.

3. Add a backend in <code>kwitter_page.js</code> and <code>kwitter_room.js</code>.

### How to add a Backend:
Fill the following sections in <code>kwitter_page.js</code> and <code>kwitter_room.js</code> with the appropriate data.

```JavaScript
firebaseConfig = {
  apiKey: "",
  authDomain: "",
  databaseURL: "",
  projectId: "",
  storageBucket: "",
  messagingSenderId: "",
  appId: ""
}
```

4. Replace all LetsChat branding.

5. Replace the LetsChat links with your custom links in the <code>navbar</code>.

#### This is where the links are located:

```HTML
<div class="collapse navbar-collapse" id="myNavbar">
		<ul class=" nav navbar-nav">
			<li><a href="filter.html">Realtime Filters</a></li>
			<li><a href="https://project-letschat.github.io/plugin-store/index.html">Plugin Store</a></li>
			<li><a href="https://project-letschat.github.io/NeoChat/index.html">NeoChat</a></li>
			<li><a href="#contact"> </a></li>
		</ul>
	</div>
```

#### This is where the name is located:

```HTML
<a class="navbar-brand" href="kwitter_room.html">
			LetsChat
		</a>
```

###### You can grab the <code>navbar</code> template from the <code>Components</code> directory, which also includes the <code>navbar.css</code> styling file that is used to theme the navbar, make sure grab and link that file to your respective HTML files too.

## Optional

- Replace the default login page with one of the login pages in the NeoLogins directory, you can check out the full guide <a href="https://github.com/Project-LetsChat/LetsChat/wiki/Login-Page-(s)/">here</a>.
- Patch in plugins from the <a href="https://project-letschat.github.io/plugin-store/">plugin store</a>.

#### Reference implementation(s)
<a href="https://project-letschat.github.io/NeoChat/index.html">NeoChat</a> is a great example of what kind of a website can be built on top of LetsChat. It is a LetsChat project that serves as a proof-of-concept/example of what a website built on top of LetsChat can be.