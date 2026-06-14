<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Index Archive</title>
    <style>
        :root {
            --bg: #ffffff;
            --text: #111111;
            --border: #e0e0e0;
            --meta: #666666;
            --accent: #000000;
        }

        @media (prefers-color-scheme: dark) {
            :root {
                --bg: #121212;
                --text: #e0e0e0;
                --border: #2d2d2d;
                --meta: #888888;
                --accent: #ffffff;
            }
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.6;
            max-width: 650px;
            margin: 40px auto;
            padding: 0 20px;
        }

        header {
            border-bottom: 2px solid var(--accent);
            padding-bottom: 20px;
            margin-bottom: 30px;
        }

        h1 {
            font-size: 1.8rem;
            font-weight: 700;
            margin: 0 0 5px 0;
            letter-spacing: -0.02em;
        }

        .description {
            color: var(--meta);
            margin: 0;
            font-size: 0.95rem;
        }

        .section-title {
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 0.1em;
            color: var(--meta);
            margin-top: 40px;
            margin-bottom: 15px;
            border-bottom: 1px solid var(--border);
            padding-bottom: 5px;
        }

        .project-card {
            padding: 15px 0;
            border-bottom: 1px dashed var(--border);
        }

        .project-card:last-child {
            border-bottom: none;
        }

        .project-header {
            display: flex;
            justify-content: space-between;
            align-items: baseline;
        }

        .project-title {
            font-weight: 600;
            font-size: 1.1rem;
            text-decoration: none;
            color: var(--text);
        }

        .project-title:hover {
            text-decoration: underline;
        }

        .status {
            font-size: 0.75rem;
            font-family: monospace;
            background: var(--border);
            padding: 2px 6px;
            border-radius: 3px;
        }

        .project-desc {
            margin: 5px 0 0 0;
            color: var(--meta);
            font-size: 0.9rem;
        }

        footer {
            margin-top: 60px;
            padding-top: 20px;
            border-top: 1px solid var(--border);
            font-size: 0.8rem;
            color: var(--meta);
            font-family: monospace;
        }
    </style>
</head>
<body>

    <header>
        <h1>Index Archive</h1>
        <p class="description">Bookmark this to keep an eye on my project updates!</p>
    </header>

    <main>
        <div class="section-title">Active Projects</div>

        <div class="project-card">
            <div class="project-header">
                <a href="#" class="project-title">Core Engine</a>
                <span class="status">v1.2.0</span>
            </div>
            <p class="project-desc">Central data architecture and indexing structure for the main database layer.</p>
        </div>

        <div class="project-card">
            <div class="project-header">
                <a href="#" class="project-title">Wiki Integration</a>
                <span class="status">WIP</span>
            </div>
            <p class="project-desc">Automated documentation pipeline and structured knowledge base system.</p>
        </div>

        <div class="section-title">System Logs</div>
        <div class="project-card">
            <div class="project-header">
                <span style="font-weight: 600;">Latest Update</span>
                <span style="color: var(--meta); font-size: 0.8rem;">2026-06-14</span>
            </div>
            <p class="project-desc">Repository initialized. Theme changed to Modernist. Minimalist config applied.</p>
        </div>
    </main>

    <footer>
        <p>// Index Archive. All data structures operational.</p>
    </footer>

</body>
</html>
