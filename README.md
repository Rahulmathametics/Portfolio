<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rahul Ghosh | Portfolio</title>
</head>

<body>

    <header>
        <h1>Rahul Ghosh</h1>
        <p>Full Stack Developer</p>
        <a href="#about">About Me</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </header>

    <main>
        <section id="about">
            <h2>About Me</h2>
            <figure>
                <img src="DSC_2249.JPG" alt="Rahul Ghosh" width="300" height="200">
                <figcaption>This is my first Hackathon</figcaption>
            </figure>
            <p>I am a passionate <strong>Full Stack</strong> developer with experience in building web applications
                using <i>modern</i> technologies.</p>
        </section>
        <section id="projects">
            <h2>Projects</h2>
            <article>
                <h3>Project 1: Portfolio Website</h3>
                <p>This is my personal portfolio website built using <strong>HTML</strong>, <strong>CSS</strong></p>
                <h3>Project 2: Todo App</h3>
                <p>A simple todo application built using <strong>JavaScript</strong> and <strong>React</strong>.</p>
                <div>
                    <h3>Skills</h3>
                    <ul>
                        <li>HTML</li>
                        <li>CSS</li>
                        <li>JavaScript</li>
                        <li>React</li>
                    </ul>
                </div>
            </article>
        </section>
        <section id="contact">
            <h2>Watch My Introduction</h2>
            <video controls src="Physics.mp4" width="200" height="300" poster="DSC_2249.JPG"></video>


        </section>
    </main>
    <footer>
        <h2>Contact Me</h2>
        <p>Email: <a href="mailto:rahulghosh050908@gmail.com">rahulghosh050908@gmail.com</a></p>
        <p>Phone: <a href="tel:+91-9475216710">+91-9475216710</a></p>

        <form>
            <label for="name">Name: </label>
            <input type="Text" id="name" name="name" required><br><br>
            <label for="email">Email: </label>
            <input type="email" id="email" name="email" required><br><br>
            <label for="message">Message: </label><br>
            <textarea id="message" name="message" rows="4" cols="50" required></textarea><br><br>

            <button type="submit">Send Message</button>


        </form>

        <p>&copy; 2026 Rahul Ghosh. All rights reserved.</p>


        <div>
            <a href="https://www.linkedin.com/in/rahul-ghosh-123456789/" target="_blank">LinkedIn</a>
            <a href="https://github.com/rahulghosh" target="_blank">GitHub</a>
        </div>
    </footer>

</body>

</html>
