<script lang="ts">
    import { theList, mySocials, faqList } from '$lib/list-data';
import {marked} from 'marked';

    // State for toggling the secret page
    let showFaq = false;

    // Helper to open instagram
    function openInsta(handle: string) {
        if (!handle) return;
        window.open(`https://instagram.com/${handle}`, '_blank');
    }

    function toggleFaq() {
        showFaq = !showFaq;
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // specific colors for pros/cons highlights
    const proColor = "rgba(72, 239, 128, 0.3)";
    const conColor = "rgba(239, 72, 72, 0.3)";
    const faqColor = "rgba(255, 206, 86, 0.3)"; 
</script>

<svelte:head>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Roboto&display=swap" rel="stylesheet">
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=0"> 
</svelte:head>

<div class="app-container">
    
    <div class="nav-bar">
        <button class="nav-left" on:click={toggleFaq}>
            <span class="chevron">‹</span> 
            {#if showFaq}
                Back to List
            {:else}
                Folders
            {/if}
        </button>
        <div class="nav-right">
            Done
        </div>
    </div>

    <div class="note-content">
        <p class="date-stamp">{new Date().toLocaleDateString('en-US', { month: 'long', day: 'numeric', hour: '2-digit', minute:'2-digit' })}</p>
        
        {#if !showFaq}
            <h1 class="note-title">Pros and Cons of Dating Me</h1>

            <p class="body-text disclaimer">
                (compiled by my friends • clicking on any of the points will take you to the insta of the person who contributed it)
            </p>

            <div class="section">
                <h2 class="section-title" style="background-color: {proColor}">Pros</h2>
                <ul class="ruled-list">
                    {#each theList.pros as group}
                        {#each group.text as point}
                            <li on:click={() => openInsta(group.handle)} role="button" tabindex="0">
                                <span class="dash">-</span> {point}
                            </li>
                        {/each}
                    {/each}
                </ul>
            </div>

            <div class="section">
                <h2 class="section-title" style="background-color: {conColor}">Cons</h2>
                <ul class="ruled-list">
                    {#each theList.cons as group}
                        {#each group.text as point}
                            <li on:click={() => openInsta(group.handle)} role="button" tabindex="0">
                                <span class="dash">-</span> {point}
                            </li>
                        {/each}
                    {/each}
                </ul>
            </div>
        {:else}
            <h1 class="note-title">Secret Page</h1>
            
            <p class="body-text disclaimer">
                (You found the secret page, yay!)
            </p>

            <div class="section">
                <h2 class="section-title" style="background-color: {faqColor}">About me, this list and FAQs</h2>
                <ul class="ruled-list">
                    {#each faqList as item}
                        <li class="faq-item">
                            <span class="dash">-</span> 
                            <div class="faq-content">
                                <div class="question">{item.question}</div>
                                <div class="answer">{@html marked(item.answer)}</div>
                            </div>
                        </li>
                    {/each}
                </ul>
            </div>
        {/if}

        <div class="footer-area">
            <h3>Find me here:</h3>
            <div class="social-tags">
                {#each mySocials as social}
                    <a href={social.url} target="_blank">@{social.platform}</a>
                {/each}
            </div>
        </div>
    </div>
</div>

<style>
    :global(body) {
        margin: 0;
        padding: 0;
        font-family: 'Roboto', cursive;
        background-color: #fcfbe9; 
        color: #4a4a4a;
        -webkit-font-smoothing: antialiased;
    }

    .app-container {
        max-width: 600px;
        margin: 0 auto;
        min-height: 100vh;
        background-color: #fcfbe9;
        display: flex;
        flex-direction: column;
        border-right: 1px solid #e0e0e0;
        border-left: 1px solid #e0e0e0;
    }

    .nav-bar {
        display: flex;
        justify-content: space-between;
        padding: 15px 20px;
        color: #d4a017;
        font-size: 1.2rem;
        font-weight: bold;
        position: sticky;
        top: 0;
        background-color: rgba(252, 251, 233, 0.95);
        z-index: 10;
        backdrop-filter: blur(5px);
    }

    .nav-left {
        background: none;
        border: none;
        color: inherit;
        font: inherit;
        cursor: pointer;
        padding: 0;
    }

    .chevron { font-size: 1.5rem; line-height: 0.8rem; vertical-align: middle; }

    .note-content { padding: 0 25px 40px 25px; }

    .date-stamp {
        text-align: center;
        color: #999;
        font-size: 0.9rem;
        margin-bottom: 10px;
    }

    .note-title {
        font-size: 3rem;
        margin: 0 0 20px 0;
        line-height: 1;
        color: #333;
    }

    .disclaimer {
        color: #888;
        font-style: italic;
        font-size: 1rem;
        margin-bottom: 30px;
    }

    .section { margin-bottom: 40px; }

    .section-title {
        display: inline-block;
        font-size: 1.8rem;
        margin-bottom: 10px;
        padding: 2px 8px;
        border-radius: 4px;
        transform: rotate(-1deg);
    }

    ul.ruled-list {
        list-style: none;
        padding: 0;
        margin: 0;
    }

    li {
        padding: 12px 0;
        font-size: 1.4rem;
        border-bottom: 1px solid #e6dfc3; 
        cursor: pointer;
        display: flex;
        align-items: flex-start; /* Ensures the dash stays at the top */
        line-height: 1.4;
        transition: background-color 0.1s;
    }

    li:active { background-color: rgba(0,0,0,0.05); }

    .dash {
        margin-right: 12px;
        color: #999;
        font-weight: bold;
        /* Prevent dash from shrinking if text is long */
        flex-shrink: 0; 
    }

    /* FAQ Specific Styling */
    .faq-content {
        display: flex;
        flex-direction: column; /* Stacks Q and A vertically */
        gap: 5px;
    }

    .question {
        font-weight: bold;
        color: #333;
    }

    .answer {
        font-size: 1.2rem;
        color: #666;
    }

    .footer-area {
        margin-top: 50px;
        text-align: center;
        opacity: 0.8;
    }

    .social-tags {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 15px;
        margin-top: 10px;
    }

    .social-tags a {
        text-decoration: none;
        color: #555;
        border: 1px solid #555;
        padding: 8px 15px;
        border-radius: 20px;
        font-size: 1.1rem;
        transition: all 0.2s;
    }

    .social-tags a:hover {
        background-color: #333;
        color: #fff;
    }
</style>