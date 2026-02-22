<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MOBIUS 2026: Literary Blogging Portal</title>
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700;900&display=swap" rel="stylesheet">
    <style>
        :root { --primary: #1a73e8; --secondary: #f1f3f4; --text: #202124; --accent: #34a853; }
        * { box-sizing: border-box; }
        body { margin: 0; font-family: 'Roboto', sans-serif; background: #fdfdfd; color: var(--text); line-height: 1.6; }

        /* Header & Navigation */
        .header-brand { background: #fff; padding: 25px 10px 10px; text-align: center; border-bottom: 1px solid #eee; }
        .nav-brand { font-size: 34px; font-weight: 900; color: var(--primary); text-decoration: none; cursor: pointer; letter-spacing: 4px; }
        .navbar { display: flex; flex-wrap: wrap; justify-content: center; background: #fff; padding: 10px; position: sticky; top: 0; z-index: 1000; box-shadow: 0 2px 8px rgba(0,0,0,0.05); gap: 8px; }
        .nav-item { padding: 8px 14px; background: var(--secondary); border-radius: 20px; color: #5f6368; font-size: 12px; font-weight: 500; cursor: pointer; border: none; transition: 0.3s; }
        .nav-item:hover, .active-nav { background: var(--primary) !important; color: #fff !important; }

        /* Content Area */
        .container { max-width: 950px; margin: 20px auto 100px; padding: 0 20px; }
        .page-card { background: #fff; padding: 30px; border-radius: 12px; box-shadow: 0 1px 3px rgba(0,0,0,0.12); border: 1px solid #e0e0e0; }
        
        /* Interactive Cards */
        .terms-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 15px; margin-top: 20px; }
        .term-card { border: 1px solid #dadce0; border-radius: 10px; padding: 20px; cursor: pointer; transition: all 0.3s ease; background: #fff; position: relative; overflow: hidden; }
        .term-card:hover { border-color: var(--primary); transform: translateY(-2px); box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
        .term-title { font-weight: 700; font-size: 17px; color: var(--primary); margin-bottom: 5px; pointer-events: none; }
        
        /* Step Timeline Styling */
        .timeline { position: relative; max-width: 100%; margin: 20px auto; padding-left: 40px; }
        .timeline::after { content: ''; position: absolute; width: 4px; background-color: var(--secondary); top: 0; bottom: 0; left: 15px; border-radius: 2px; }
        .step-container { position: relative; margin-bottom: 30px; }
        .step-container::before { content: ''; position: absolute; width: 16px; height: 16px; left: -31px; background-color: var(--primary); border: 4px solid #fff; top: 5px; border-radius: 50%; z-index: 1; }
        .step-content { padding: 15px 20px; background: #f8f9fa; border-radius: 8px; border-left: 5px solid var(--primary); }
        .step-num { font-weight: 900; color: var(--primary); font-size: 12px; text-transform: uppercase; display: block; }
        .step-text { font-weight: 600; font-size: 16px; margin: 5px 0; }
        .step-cite { font-size: 11px; color: #888; }

        /* Revealed Info Content */
        .info-content { max-height: 0; opacity: 0; transition: all 0.4s ease-in-out; border-top: 0px solid transparent; overflow: hidden; }
        .term-card.active .info-content { max-height: 1000px; opacity: 1; margin-top: 15px; padding-top: 15px; border-top: 1px dashed #ccc; }
        .info-section { padding: 10px; border-radius: 6px; margin-bottom: 10px; font-size: 14px; background: #e8f0fe; color: #174ea6; border-left: 4px solid #1a73e8; }
        .label { font-weight: 900; font-size: 11px; text-transform: uppercase; display: block; margin-bottom: 4px; opacity: 0.7; }
        
        .anatomy-img { max-width: 100%; height: auto; border-radius: 8px; margin-top: 15px; border: 1px solid #ddd; }
    </style>
</head>
<body>

<div class="header-brand">
    <a class="nav-brand" onclick="loadPage('home')">MOBIUS 2026</a>
</div>

<div class="navbar">
    <button class="nav-item" id="btn-home" onclick="loadPage('home')">Home</button>
    <button class="nav-item" id="btn-about" onclick="loadPage('about')">About</button>
    <button class="nav-item" id="btn-motivator" onclick="loadPage('motivator')">Motivation</button>
    <button class="nav-item" id="btn-factors" onclick="loadPage('factors')">Guidelines</button>
    <button class="nav-item" id="btn-types" onclick="loadPage('types')">Types</button>
    <button class="nav-item" id="btn-platforms" onclick="loadPage('platforms')">Platforms</button>
    <button class="nav-item" id="btn-parts" onclick="loadPage('parts')">Parts</button>
    <button class="nav-item" id="btn-samples" onclick="loadPage('samples')">Samples</button>
    <button class="nav-item" id="btn-steps" onclick="loadPage('steps')">Steps</button>
</div>

<div class="container" id="content"></div>

<script>
function toggleCard(card) { card.classList.toggle('active'); }

function createCard(title, moduleText) {
    return `
    <div class="term-card" onclick="toggleCard(this)">
        <div class="term-title">${title}</div>
        <div class="info-content">
            <div class="info-section"><span class="label">Course Module Content</span>${moduleText}</div>
        </div>
    </div>`;
}

function loadPage(page) {
    const c = document.getElementById("content");
    document.querySelectorAll('.nav-item').forEach(b => b.classList.remove('active-nav'));
    document.getElementById('btn-' + page).classList.add('active-nav');

    if (page === 'home') {
        c.innerHTML = `<div class="page-card"><h1>Welcome</h1><p>Explore the 21st Century Literature Blogging module content through the interactive tabs above.</p></div>`;
    }

    if (page === 'about') {
        c.innerHTML = `
        <div class="page-card">
            <h1>Defining the Blog</h1>
            <div class="terms-grid">
                ${createCard('The Web Log', 'Blog is short for web log. It is an act of creating and maintaining a blog that is regularly updated and typically run by an individual or small group.')}
                ${createCard('Nature of Content', 'It is written in an informal or conversational style. It is like an online diary or journal, but created for an audience.')}
                ${createCard('History', 'Evolved in 1999 by Peter Merholz, becoming a phenomenon for personal, commercial, and business activities.')}
                ${createCard('Educational Venue', 'A venue where learners can reflect, comment, question, and communicate outside the classroom in an authentic environment.')}
            </div>
        </div>`;
    }

    if (page === 'motivator') {
        c.innerHTML = `
        <div class="page-card">
            <h1>Blog as Learning Motivator</h1>
            <div class="terms-grid">
                ${createCard('Engagement', 'Increased motivation and literacy engagement as students read, write, and create for meaningful purposes.')}
                ${createCard('Peer Interaction', 'Students focus on clearly stating ideas to attract posts and feedback from peers.')}
                ${createCard('Authentic Audience', 'Access to a wide audience of peers gives students a purpose for writing beyond the teacher.')}
                ${createCard('Inclusion', 'Reticent students have the option to join conversations later by writing or replying to comments.')}
                ${createCard('Critical Thinking', 'Promotes higher order thinking like questioning texts and thinking critically about an author’s message.')}
            </div>
        </div>`;
    }

    if (page === 'factors') {
        c.innerHTML = `
        <div class="page-card">
            <h1>Success Factors</h1>
            <div class="terms-grid">
                ${createCard('Clear Guidelines', "Don't just dive in. Bloggers must have clear guidelines and expectations.")}
                ${createCard('Academic Focus', "Don't confuse blogging with social networking; the academic focus must remain clear.")}
                ${createCard('Avoid Freebies', "Free sites often lack educator control and include distracting advertisements.")}
                ${createCard('Discussion Flow', "Avoid forcing a sequential style; reverse chronological order can sometimes hinder discussions.")}
                ${createCard('Teacher Role', "Teachers should offer constructive comments and share input on the blog.")}
            </div>
        </div>`;
    }

    if (page === 'types') {
        c.innerHTML = `
        <div class="page-card">
            <h1>Types of Literary Blogs</h1>
            <div class="terms-grid">
                ${createCard('Poetry Blog', 'Brings longevity to the art, increasing visibility and sparking community interest.')}
                ${createCard('Short Story Blog', 'Good for telling prose fiction that can be read in one sitting with compelling characters.')}
                ${createCard('Music Blogs', 'Critiques on trending music like jazz, pop, and heavy metal.')}
                ${createCard('Personal Blogs', 'Writers share daily life to make a difference or influence readers.')}
                ${createCard('Movie Blogs', 'Covers news and reviews; bloggers generate buzz for upcoming films.')}
                ${createCard('Vlog', 'A video blog where the primary medium is video with supporting metadata.')}
            </div>
        </div>`;
    }

    if (page === 'platforms') {
        c.innerHTML = `
        <div class="page-card">
            <h1>Blogging Platforms</h1>
            <div class="terms-grid">
                ${createCard('WordPress', 'Powers over 30% of websites. Best for full control over the blog’s future.')}
                ${createCard('Blogger', 'Free Google service; easy for non-tech-savvy users like students.')}
                ${createCard('Tumblr', 'Microblogging platform with social features like reblogging.')}
                ${createCard('Medium', 'Community of writers and experts with limited social networking features.')}
                ${createCard('Ghost', 'Minimalist platform entirely focused on the writing experience.')}
            </div>
        </div>`;
    }

    if (page === 'parts') {
        c.innerHTML = `
        <div class="page-card">
            <h1>Blog Anatomy</h1>
            <div class="terms-grid">
                ${createCard('Navigation', 'Includes the Header Area and Navigation Bar.')}
                ${createCard('Core Post', 'Consists of the Title, Featured Photo, and Blog Post.')}
                ${createCard('Interactivity', 'Includes Tags/Sharing buttons and the Review/Comment section.')}
            </div>
        </div>`;
    }

    if (page === 'samples') {
        c.innerHTML = `
        <div class="page-card">
            <h1>Visual Sample</h1>
            <img src="image_042dbc.jpg" alt="Blog Anatomy" class="anatomy-img" onerror="this.src='https://via.placeholder.com/800x600?text=image_042dbc.jpg+Missing'">
            <p style="font-size: 13px; color: #666; font-style: italic; text-align: center;">Visual breakdown of blog parts.</p>
        </div>`;
    }

    if (page === 'steps') {
        c.innerHTML = `
        <div class="page-card">
            <h1>Steps to Start a Blog</h1>
            <div class="timeline">
                <div class="step-container"><div class="step-content"><span class="step-num">Step 1</span><p class="step-text">Choose a topic and write a headline</p><span class="step-cite"></span></div></div>
                <div class="step-container"><div class="step-content"><span class="step-num">Step 2</span><p class="step-text">Write the lead paragraph</p><span class="step-cite"></span></div></div>
                <div class="step-container"><div class="step-content"><span class="step-num">Step 3</span><p class="step-text">List main points in the body</p><span class="step-cite"></span></div></div>
                <div class="step-container"><div class="step-content"><span class="step-num">Step 4</span><p class="step-text">Write your call-to-action</p><span class="step-cite"></span></div></div>
                <div class="step-container"><div class="step-content"><span class="step-num">Step 5</span><p class="step-text">Edit and revise</p><span class="step-cite"></span></div></div>
                <div class="step-container"><div class="step-content"><span class="step-num">Step 6</span><p class="step-text">Proofread your work</p><span class="step-cite"></span></div></div>
                <div class="step-container"><div class="step-content"><span class="step-num">Step 7</span><p class="step-text">Publish</p><span class="step-cite"></span></div></div>
            </div>
        </div>`;
    }
}

loadPage('home');
</script>
</body>
</html>
