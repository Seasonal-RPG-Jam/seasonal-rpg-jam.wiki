<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Seasonal RPG Jam</h1>
<h2>Setup</h2>
<h3>1. Install the tools</h3>
<ul>
<li><a href="https://git-scm.com/downloads">Git</a> (Git LFS is included with Git for Windows; on macOS run <code>brew install git-lfs</code>)</li>
<li><a href="https://unity.com/download">Unity Hub</a> with Unity <strong><code>&lt;VERSION&gt;</code></strong> (check <code>ProjectSettings/ProjectVersion.txt</code> if unsure)</li>
</ul>
<h3>2. Enable Git LFS (once per machine)</h3>
<pre><code class="language-bash">git lfs install
</code></pre>
<p>Skip this and you'll get tiny placeholder files instead of real art and audio.</p>
<h3>3. Clone the repo</h3>
<pre><code class="language-bash">git clone https://github.com/&lt;ORG&gt;/&lt;REPO&gt;.git
</code></pre>
<p>If textures or audio look broken after cloning, run <code>git lfs pull</code>.</p>
<h3>4. Open the project</h3>
<p>In Unity Hub, click <strong>Add &gt; Add project from disk</strong> and select the cloned folder. The first open takes a few minutes while Unity rebuilds <code>Library/</code>.</p>
<h2>Working together</h2>
<ul>
<li><strong>Pull before you start working</strong>, and commit small and often.</li>
<li><strong>Always commit <code>.meta</code> files</strong> along with the asset they belong to. Missing <code>.meta</code> files break references for everyone else.</li>
<li><strong>Avoid editing the same scene as someone else.</strong> Scenes merge badly. Call dibs in chat, or work in prefabs.</li>
<li><strong>Lock binary source files</strong> (<code>.psd</code>, <code>.blend</code>) before editing:
<pre><code class="language-bash">git lfs lock Assets/path/to/file.psdgit lfs unlock Assets/path/to/file.psd
</code></pre></li>
<li><strong>Never commit</strong> <code>Library/</code>, <code>Temp/</code>, <code>Logs/</code>, <code>UserSettings/</code>, or IDE folders. The <code>.gitignore</code> handles this, but double check <code>git status</code> before committing.</li>
</ul>
<h2>Troubleshooting</h2>

Problem | Fix
-- | --
Pink materials or missing textures | git lfs pull
"LF will be replaced by CRLF" warnings | Harmless, safe to ignore
Unity asks to upgrade the project | Close it and install the exact version above instead

</body></html><!--EndFragment-->
</body>
</html># Seasonal RPG Jam