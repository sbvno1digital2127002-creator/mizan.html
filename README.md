<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Web Development Guide</title>

    <style>

        /* =========================
           BASIC SETTINGS
        ========================= */

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f4f7fb;
            color: #222;
            line-height: 1.6;
        }


        /* =========================
           NAVIGATION BAR
        ========================= */

        header {
            background: #111827;
            padding: 15px 5%;
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        nav {
            display: flex;
            align-items: center;
            gap: 20px;
            flex-wrap: wrap;
        }

        nav h2 {
            color: white;
            margin-right: auto;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            color: #60a5fa;
        }


        /* =========================
           HOME
        ========================= */

        .hero {
            min-height: 550px;

            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;

            text-align: center;

            padding: 50px 10%;

            background: linear-gradient(
                135deg,
                #1e3a8a,
                #2563eb
            );

            color: white;
        }

        .hero h1 {
            font-size: 50px;
            margin-bottom: 20px;
        }

        .hero p {
            max-width: 750px;
            font-size: 20px;
        }


        /* =========================
           BUTTON
        ========================= */

        button {
            margin-top: 25px;

            padding: 13px 25px;

            border: none;
            border-radius: 8px;

            background: #facc15;
            color: #111827;

            font-size: 16px;
            font-weight: bold;

            cursor: pointer;
        }

        button:hover {
            transform: scale(1.05);
        }


        /* =========================
           SECTIONS
        ========================= */

        section {
            max-width: 1100px;
            margin: auto;
            padding: 70px 25px;
        }

        section h2 {
            font-size: 35px;
            margin-bottom: 20px;
            color: #1e3a8a;
        }

        section h3 {
            margin-top: 20px;
            margin-bottom: 10px;
        }


        /* =========================
           CARDS
        ========================= */

        .cards {
            display: grid;

            grid-template-columns:
            repeat(auto-fit, minmax(220px, 1fr));

            gap: 20px;

            margin-top: 25px;
        }

        .card {
            background: white;

            padding: 25px;

            border-radius: 12px;

            box-shadow:
            0 5px 15px rgba(0,0,0,0.1);

            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card h3 {
            color: #2563eb;
        }


        /* =========================
           CODE EXAMPLES
        ========================= */

        .code-box {
            background: #111827;

            color: #e5e7eb;

            padding: 20px;

            margin: 20px 0;

            border-radius: 10px;

            overflow-x: auto;
        }

        .code-box code {
            font-family: monospace;
            font-size: 15px;
        }


        /* =========================
           TABLE
        ========================= */

        table {
            width: 100%;

            border-collapse: collapse;

            margin-top: 25px;

            background: white;
        }

        th,
        td {
            border: 1px solid #ccc;

            padding: 12px;

            text-align: left;
        }

        th {
            background: #2563eb;
            color: white;
        }


        /* =========================
           FLOW
        ========================= */

        .flow {
            display: grid;
            gap: 15px;
            margin-top: 25px;
        }

        .flow-box {
            background: white;

            padding: 20px;

            border-left: 5px solid #2563eb;

            border-radius: 8px;
        }


        /* =========================
           LIST
        ========================= */

        ul {
            margin-left: 25px;
            margin-top: 15px;
        }

        li {
            margin-bottom: 8px;
        }


        /* =========================
           FOOTER
        ========================= */

        footer {
            background: #111827;

            color: white;

            text-align: center;

            padding: 40px;
        }


        /* =========================
           MOBILE
        ========================= */

        @media (max-width: 700px) {

            .hero h1 {
                font-size: 35px;
            }

            nav {
                justify-content: center;
            }

            nav h2 {
                width: 100%;
                text-align: center;
            }

            table {
                font-size: 13px;
            }
        }

    </style>

</head>


<body>


    <!-- ==================================
         NAVIGATION
    =================================== -->

    <header>

        <nav>

            <h2>WebDev Guide</h2>

            <a href="#home">Home</a>

            <a href="#html">HTML</a>

            <a href="#css">CSS</a>

            <a href="#javascript">JavaScript</a>

            <a href="#frontend">Frontend</a>

            <a href="#backend">Backend</a>

            <a href="#careers">Careers</a>

        </nav>

    </header>



    <!-- ==================================
         HOME
    =================================== -->

    <div class="hero" id="home">

        <h1>Introduction to Web Development</h1>

        <p>
            Learn how websites are created using HTML,
            CSS and JavaScript.
        </p>

        <button onclick="startLearning()">
            Start Learning
        </button>

    </div>



    <!-- ==================================
         INTRODUCTION
    =================================== -->

    <section>

        <h2>What is Web Development?</h2>

        <p>
            Web development is the process of creating
            websites and web applications that run in
            web browsers.
        </p>

        <br>

        <p>
            Web development mainly includes frontend
            development and backend development.
        </p>

    </section>



    <!-- ==================================
         HTML
    =================================== -->

    <section id="html">

        <h2>1. HTML</h2>

        <h3>What is HTML?</h3>

        <p>
            HTML stands for
            <b>HyperText Markup Language</b>.
        </p>

        <p>
            HTML creates the basic structure of a webpage.
        </p>


        <h3>Example</h3>

        <div class="code-box">

            <code>

&lt;h1&gt;My Website&lt;/h1&gt;

&lt;p&gt;This is my website.&lt;/p&gt;

&lt;a href="https://www.google.com"&gt;
    Visit Google
&lt;/a&gt;

            </code>

        </div>


        <h3>Important HTML Tags</h3>


        <table>

            <tr>
                <th>Tag</th>
                <th>Purpose</th>
                <th>Example</th>
            </tr>


            <tr>
                <td>&lt;h1&gt;</td>

                <td>
                    Creates a main heading
                </td>

                <td>
                    &lt;h1&gt;Hello&lt;/h1&gt;
                </td>
            </tr>


            <tr>
                <td>&lt;p&gt;</td>

                <td>
                    Creates a paragraph
                </td>

                <td>
                    &lt;p&gt;Hello World&lt;/p&gt;
                </td>
            </tr>


            <tr>
                <td>&lt;a&gt;</td>

                <td>
                    Creates a hyperlink
                </td>

                <td>
                    &lt;a href="https://google.com"&gt;Google&lt;/a&gt;
                </td>
            </tr>


            <tr>
                <td>&lt;img&gt;</td>

                <td>
                    Displays an image
                </td>

                <td>
                    &lt;img src="photo.jpg"&gt;
                </td>
            </tr>


            <tr>
                <td>&lt;button&gt;</td>

                <td>
                    Creates a button
                </td>

                <td>
                    &lt;button&gt;Click&lt;/button&gt;
                </td>
            </tr>


            <tr>
                <td>&lt;div&gt;</td>

                <td>
                    Creates a container
                </td>

                <td>
                    &lt;div&gt;Content&lt;/div&gt;
                </td>
            </tr>

        </table>

    </section>



    <!-- ==================================
         CSS
    =================================== -->

    <section id="css">

        <h2>2. CSS</h2>

        <h3>What is CSS?</h3>

        <p>
            CSS stands for
            <b>Cascading Style Sheets</b>.
        </p>

        <p>
            CSS is used to design and style HTML elements.
        </p>


        <h3>Example</h3>

        <div class="code-box">

            <code>

.title {

    color: blue;

    font-size: 40px;

    text-align: center;

    background-color: lightgray;

}

            </code>

        </div>


        <h3>Common CSS Properties</h3>

        <ul>

            <li>
                <b>color</b> → Changes text color
            </li>

            <li>
                <b>background-color</b> → Changes background
            </li>

            <li>
                <b>font-size</b> → Changes text size
            </li>

            <li>
                <b>margin</b> → Outside spacing
            </li>

            <li>
                <b>padding</b> → Inside spacing
            </li>

            <li>
                <b>border</b> → Creates a border
            </li>

            <li>
                <b>width</b> → Controls width
            </li>

            <li>
                <b>height</b> → Controls height
            </li>

        </ul>

    </section>



    <!-- ==================================
         JAVASCRIPT
    =================================== -->

    <section id="javascript">

        <h2>3. JavaScript</h2>

        <h3>What is JavaScript?</h3>

        <p>
            JavaScript is a programming language that
            makes webpages interactive.
        </p>


        <h3>Example</h3>

        <div class="code-box">

            <code>

function hello() {

    alert("Hello World!");

}

            </code>

        </div>


        <button onclick="hello()">
            Try JavaScript
        </button>

    </section>



    <!-- ==================================
         FRONTEND
    =================================== -->

    <section id="frontend">

        <h2>Frontend Development</h2>

        <p>
            Frontend is the part of a website that
            users can see and interact with.
        </p>


        <div class="cards">


            <div class="card">

                <h3>HTML</h3>

                <p>
                    Creates the structure
                    of the webpage.
                </p>

            </div>


            <div class="card">

                <h3>CSS</h3>

                <p>
                    Creates the design
                    and layout.
                </p>

            </div>


            <div class="card">

                <h3>JavaScript</h3>

                <p>
                    Adds interaction
                    and functionality.
                </p>

            </div>


        </div>

    </section>



    <!-- ==================================
         BACKEND
    =================================== -->

    <section id="backend">

        <h2>Backend Development</h2>

        <p>
            Backend is the part of a website that
            works behind the scenes.
        </p>

        <br>

        <p>
            Backend can handle servers, databases,
            user accounts, authentication and APIs.
        </p>


        <h3>Backend Technologies</h3>

        <ul>

            <li>Node.js</li>

            <li>Python</li>

            <li>Java</li>

            <li>PHP</li>

            <li>C#</li>

        </ul>


        <h3>Popular Databases</h3>

        <ul>

            <li>MySQL</li>

            <li>MongoDB</li>

            <li>PostgreSQL</li>

        </ul>

    </section>



    <!-- ==================================
         HOW WEBSITE WORKS
    =================================== -->

    <section>

        <h2>How Does a Website Work?</h2>


        <div class="flow">


            <div class="flow-box">

                <h3>1. User</h3>

                <p>
                    The user enters a website
                    address in a browser.
                </p>

            </div>


            <div class="flow-box">

                <h3>2. Browser</h3>

                <p>
                    The browser sends a request
                    to the server.
                </p>

            </div>


            <div class="flow-box">

                <h3>3. Server</h3>

                <p>
                    The server processes the request
                    and finds the required data.
                </p>

            </div>


            <div class="flow-box">

                <h3>4. Response</h3>

                <p>
                    The server sends the required
                    files and data back.
                </p>

            </div>


            <div class="flow-box">

                <h3>5. Webpage</h3>

                <p>
                    The browser uses HTML, CSS and
                    JavaScript to display the webpage.
                </p>

            </div>


        </div>

    </section>



    <!-- ==================================
         CODE EXAMPLES
    =================================== -->

    <section>

        <h2>HTML Code Examples</h2>


        <div class="code-box">

            <h3>1. Heading</h3>

            <code>
                &lt;h1&gt;My Website&lt;/h1&gt;
            </code>

        </div>


        <div class="code-box">

            <h3>2. Paragraph</h3>

            <code>
                &lt;p&gt;Welcome to my website.&lt;/p&gt;
            </code>

        </div>


        <div class="code-box">

            <h3>3. Link</h3>

            <code>

&lt;a href="https://www.google.com"&gt;
    Open Google
&lt;/a&gt;

            </code>

            <p>
                <b>href</b> specifies where the link goes.
            </p>

        </div>


        <div class="code-box">

            <h3>4. Image</h3>

            <code>

&lt;img src="photo.jpg"
     alt="My Photo"&gt;

            </code>

        </div>


        <div class="code-box">

            <h3>5. Button</h3>

            <code>

&lt;button&gt;
    Click Me
&lt;/button&gt;

            </code>

        </div>


        <div class="code-box">

            <h3>6. CSS</h3>

            <code>

h1 {

    color: red;

    font-size: 40px;

}

            </code>

        </div>


        <div class="code-box">

            <h3>7. JavaScript</h3>

            <code>

function welcome() {

    alert("Welcome!");

}

            </code>

        </div>

    </section>



    <!-- ==================================
         CAREERS
    =================================== -->

    <section id="careers">

        <h2>Careers in Web Development</h2>


        <div class="cards">


            <div class="card">

                <h3>Frontend Developer</h3>

                <p>
                    Creates the visible part
                    of websites.
                </p>

            </div>


            <div class="card">

                <h3>Backend Developer</h3>

                <p>
                    Works with servers,
                    databases and APIs.
                </p>

            </div>


            <div class="card">

                <h3>Full-Stack Developer</h3>

                <p>
                    Works with both frontend
                    and backend development.
                </p>

            </div>


            <div class="card">

                <h3>Web Designer</h3>

                <p>
                    Focuses on website design,
                    layout and user experience.
                </p>

            </div>


            <div class="card">

                <h3>Web Application Developer</h3>

                <p>
                    Creates interactive
                    web applications.
                </p>

            </div>


        </div>

    </section>



    <!-- ==================================
         FOOTER
    =================================== -->

    <footer>

        <h2>Keep Learning Web Development!</h2>

        <p>
            HTML → CSS → JavaScript →
            Frontend → Backend → Full Stack
        </p>

        <p>
            © 2026 WebDev Guide
        </p>

    </footer>



    <!-- ==================================
         JAVASCRIPT
    =================================== -->

    <script>

        function startLearning() {

            alert(
                "Great! Start with HTML, then learn CSS and JavaScript."
            );

        }


        function hello() {

            alert(
                "Hello! You just executed JavaScript!"
            );

        }

    </script>


</body>

</html>
