> [!note] 
> The extension is going to have a pretty big change to the backend; this guide *should* remain the same.

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Adding Platform Support - Developer Guide</h1>
<p>This guide explains how to add support for new music streaming platforms to the extension.</p>
<h2>Overview</h2>
<p>Platform support is added by creating a content script that:</p>
<ol>
<li><strong>Detects</strong> when songs change on the platform</li>
<li><strong>Locates</strong> artist name and song title elements</li>
<li><strong>Calls</strong> the <code>DecideBadge()</code> function with platform-specific parameters</li>
</ol>
<h2>Step-by-Step Implementation</h2>
<h3>1. Identify Platform Elements</h3>
<p>Use your browser's developer tools to find the CSS selectors for:</p>
<ul>
<li><strong>Artist name element</strong> - Where the artist's name is displayed</li>
<li><strong>Song title element</strong> - Where the song title is displayed (for change detection)</li>
<li><strong>Badge location</strong> - Where you want the AI/Human badge to appear</li>
<li><strong>Skip element</strong> - What element to hide when skipping AI content (usually the next/skip button)</li>
</ul>
<h3>2. Create Your Content Script</h3>
<p>Here's the basic structure using YouTube Music as an example:</p>
<pre><code class="language-javascript">console.log("loaded on [YOUR PLATFORM]!")

// Track current song to detect changes
let currentArtist = null;
let currentTitle = null;

// Find the skip/next button (for auto-skip feature)
const nextButton = document.querySelector('[YOUR NEXT BUTTON SELECTOR]');

function checkAndUpdateBadge() {
    // Find artist and title elements
    const artistElement = document.querySelector('[YOUR ARTIST SELECTOR]');
    const titleElement = document.querySelector('[YOUR TITLE SELECTOR]');
    
    if (artistElement &amp;&amp; titleElement) {
        const newArtist = artistElement.textContent.trim();
        const newTitle = titleElement.textContent.trim();
        
        // Check if song changed
        if (newArtist !== currentArtist || newTitle !== currentTitle) {
            console.log("Song changed:", currentTitle, "by", currentArtist, 
                       "-&gt;", newTitle, "by", newArtist);
            currentArtist = newArtist;
            currentTitle = newTitle;
            
            // Call DecideBadge with platform-specific parameters
            DecideBadge(
                '75px',                    // AI badge width
                '50px',                    // Human badge width
                '[YOUR ARTIST SELECTOR]',  // Artist selector
                '[YOUR BADGE LOCATION]',   // Where to show badge
                nextButton,                // What to skip
                'auto'                     // Badge padding
            );
        }
    }
}

function observePlayerBar() {
    // Find the main player container
    const playerBar = document.querySelector('[YOUR PLAYER CONTAINER]');
    
    if (playerBar) {
        // Watch for DOM changes
        const observer = new MutationObserver(() =&gt; {
            checkAndUpdateBadge();
        });
        
        observer.observe(playerBar, {
            childList: true,      // Watch for added/removed elements
            subtree: true,        // Watch all descendants
            characterData: true,  // Watch text changes
            attributes: true      // Watch attribute changes
        });
        
        // Optional: Also listen to video timeupdate events
        const videoElement = document.querySelector('video');
        if (videoElement) {
            let lastCheck = 0;
            videoElement.addEventListener('timeupdate', () =&gt; {
                // Check every 2 seconds or on seek
                if (videoElement.currentTime - lastCheck &gt; 2 || 
                    videoElement.currentTime &lt; lastCheck) {
                    lastCheck = videoElement.currentTime;
                    checkAndUpdateBadge();
                }
            });
        }
        
        // Initial check when page loads
        checkAndUpdateBadge();
    } else {
        // Player not ready yet, try again
        setTimeout(observePlayerBar, 500);
    }
}

// Start observing
observePlayerBar();
</code></pre>
<h2>Real-World Example: YouTube Music</h2>
<p>Here's how the YouTube Music implementation works:</p>
<pre><code class="language-javascript">// YouTube Music specific selectors
const artistSelector = '.subtitle.ytmusic-player-bar a';
const titleSelector = '.title.ytmusic-player-bar';
const playerContainer = 'ytmusic-player-bar';
const badgeLocation = '#left-controls &gt; span';
const nextButton = 'tp-yt-paper-icon-button[aria-label="Next song"]';

// Badge sizing for YouTube Music's layout
DecideBadge('75px', '50px', artistSelector, badgeLocation, nextButton, 'auto');
</code></pre>
<h2>Key Components Explained</h2>
<h3>Change Detection</h3>
<pre><code class="language-javascript">if (newArtist !== currentArtist || newTitle !== currentTitle) {
    // Song changed - update badge
}
</code></pre>
<p>Prevents unnecessary badge updates by comparing against previously stored values.</p>
<h3>MutationObserver</h3>
<pre><code class="language-javascript">const observer = new MutationObserver(() =&gt; {
    checkAndUpdateBadge();
});
</code></pre>
<p>Watches the player container for any DOM changes that might indicate a song change.</p>
<h3>Retry Logic</h3>
<pre><code class="language-javascript">if (playerBar) {
    // Setup observer
} else {
    setTimeout(observePlayerBar, 500);
}
</code></pre>
<p>Handles cases where the player isn't loaded immediately when the script runs.</p>
<h2>Badge Parameter Guidelines</h2>

Parameter | Typical Values | Notes
-- | -- | --
AIwidth | '75px' - '100px' | Width for AI warning badge
humanWidth | '50px' - '75px' | Width for human artist badge
selector | Platform-specific | CSS selector for artist name
badgeLocation | Platform-specific | Where badge appears in UI
skipElement | Next/skip button | Element to trigger when skipping
padding | 'auto' or '10px' | Spacing around badge


<h2>Testing Your Implementation</h2>
<ol>
<li><strong>Load your content script</strong> into the extension</li>
<li><strong>Navigate to the platform</strong> and play a song</li>
<li><strong>Check the console</strong> for your "loaded on [platform]" message</li>
<li><strong>Verify</strong> the badge appears in the correct location</li>
<li><strong>Test song changes</strong> - badge should update automatically</li>
<li><strong>Test with AI artists</strong> - warning badge and skip should work</li>
</ol>
<h2>Common Platforms &amp; Tips</h2>
<h3>Spotify Web Player</h3>
<ul>
<li>Look for <code>.playback-bar</code> or similar player containers</li>
<li>Artist info often in <code>[data-testid="context-item-info-artist"]</code></li>
<li>May use React, so watch for component re-renders</li>
</ul>
<h3>Apple Music Web</h3>
<ul>
<li>Player usually in <code>.web-chrome-playback-controls</code></li>
<li>Artist links typically in <code>.playback-info</code> area</li>
<li>May require observing multiple containers</li>
</ul>
<h3>SoundCloud</h3>
<ul>
<li>Player in <code>.playControls</code></li>
<li>Artist info in <code>.playbackSoundBadge</code></li>
<li>Watch for AJAX navigation between tracks</li>
</ul>
<h3>Bandcamp</h3>
<ul>
<li>Simpler DOM structure</li>
<li>Player in <code>.inline_player</code></li>
<li>May need different detection for albums vs singles</li>
</ul>
<h2>Troubleshooting</h2>
<p><strong>Badge doesn't appear:</strong></p>
<ul>
<li>Check console for "Artist element not found" messages</li>
<li>Verify your CSS selectors are correct</li>
<li>Ensure <code>DecideBadge()</code> is being called</li>
</ul>
<p><strong>Badge doesn't update:</strong></p>
<ul>
<li>Verify your MutationObserver is watching the right container</li>
<li>Check if platform uses shadow DOM (requires different approach)</li>
<li>Add more <code>console.log()</code> statements to trace execution</li>
</ul>
<p><strong>Skip doesn't work:</strong></p>
<ul>
<li>Confirm <code>nextButton</code> selector is correct</li>
<li>Check if button requires a click event vs programmatic trigger</li>
<li>Verify <code>skipAI</code> setting is enabled in storage</li>
</ul>
<h2>Submitting Your Platform Support</h2>
<p>Once you've successfully implemented support for a new platform:</p>
<ol>
<li>Test thoroughly with multiple songs and artists</li>
<li>Document the selectors you used</li>
<li>Submit a pull request with your content script</li>
<li>Include the platform URL pattern for the manifest</li>
</ol>
<hr>
<p><strong>Need help?</strong> Check existing platform implementations in the repository for reference patterns and best practices. Note that YT music has the simplest implementation!</p></body></html><!--EndFragment-->
</body>
</html>