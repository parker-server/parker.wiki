### The Problem with Comic Servers

Most comic server applications treat your comic files as input - they extract metadata into a database, and from that point forward, the database becomes the source of truth. You can edit metadata in the UI, add to reading lists, change publishers, fix creator credits... but none of it touches your actual files.

This creates a fundamental problem: your collection is no longer portable.

Move to a different server? Migrate to new software? Your database doesn't come with you. Your carefully curated reading lists, your metadata corrections, your organizational work - all locked in that application's database.

Your comic files are just dumb containers. The actual knowledge about your collection lives elsewhere.

***

### Parker's Philosophy: The File is the Source of Truth

Parker takes a different approach: the comic file itself is authoritative.

Everything Parker knows about your comics comes from the `ComicInfo.xml` metadata file embedded inside each comic archive. When you scan your library, Parker reads these files and stores the data in its database for fast access - but the database is just a cache.

The file is truth. The database is a performance optimization.

**What This Means in Practice**
- **Portable Collection**: Your comics can move between systems, servers, or applications. The metadata travels with them.
- **Backup Your Files, Backup Your Collection**: Your organizational work is in the files themselves, not locked in a database.
- **No Database Drift**: Parker will never show you metadata that doesn't match what's in your files. Re-scan and Parker updates to match the files.
- **Files Work Everywhere**: Any tool that reads ComicInfo.xml (ComicTagger, Mylar3, other servers) can work with your collection.

***

### What Parker Is

Parker is a modern, fast, beautiful comic server for people who care about their files.

**Built for File Integrity**
- Read-only volume support (your comics stay safe)
- ComicInfo.xml as the authoritative source
- No hidden database-only metadata
- What you see is what's in your files

**Built for Performance**
- Parallel scanning with configurable core usage
- Efficient thumbnail generation
- Smart color extraction for dynamic backgrounds
- Optimized for large collections (10,000+ comics)

**Built for Usability**
- Netflix-style rails interface
- Comprehensive reading statistics
- Pull lists for weekly tracking
- Collections, Reading Lists, and Story Arcs
- Parental controls with age ratings
- Modern, responsive design

**Built for Transparency**
- Detailed admin reports
- Real-time scan progress
- Resource usage visibility
- Clear logging

***

### What Parker Is Not

Parker is opinionated software. It's built with specific principles in mind, and that means it's not for everyone.

**Parker Does NOT:**
- ❌ Let you edit metadata in the UI that writes only to the database
    - If you want to change metadata, you edit the ComicInfo.xml file and re-scan
    - This is by design, not a missing feature
- ❌ Support read/write comic volumes by default
    - Most Parker deployments use read-only mounts for safety
    - Your comics shouldn't be modified by server software
- ❌ Try to be everything to everyone
    - Parker does comic management well, not manga, not books, not audio
    - Focus over feature bloat

***

### Who Parker Is For

**You'll Love Parker If:**
- ✅ You care about file portability and want your collection to be self-contained
- ✅ You want a modern, beautiful interface that doesn't feel like enterprise software from 2010
- ✅ You prefer read-only mounts and keeping your comics safe from accidental modification
- ✅ You're willing to use external tools (ComicTagger, Mylar3) for bulk metadata editing
- ✅ You value performance and want fast scanning on large libraries
- ✅ You want transparency about what the server is doing with your files

**Parker Might Not Be For You If:**
- ❌ You want to edit all metadata directly in the web UI
- ❌ You prefer database-driven metadata over file-based
- ❌ You need manga-specific features (right-to-left reading is supported, but it's not the focus)
- ❌ You want the server to modify your files directly

***

### The "Peter Parker" Philosophy

Parker follows a simple principle: do one thing exceptionally well.

Just like Peter Parker is Spider-Man (not Spider-Man-Wolverine-Iron-Man), Parker is a comic server. Not a comic-and-manga-and-book-and-audio server. Just comics.

This focus means:
- **Better performance** - optimized for comic formats and workflows
- **Clearer UX** - no compromises for multiple media types
- **Cleaner codebase** - easier to maintain and improve
- **Stronger identity** - you know what you're getting

***

### Technical Philosophy

Why SQLite?

Parker uses SQLite (with WAL mode) because:
- **Simple deployment** - no separate database server required
- **Fast enough** - SQLite handles millions of rows easily
- **Reliable **- battle-tested, ACID compliant
- **Portable **- your database is a single file

For a self-hosted comic server, SQLite is the right tool for the job.

Why Python + FastAPI?

- **Modern async framework** - excellent performance
- **Type hints** - fewer bugs, better tooling
- **Rich ecosystem** - great libraries for image processing, archives, etc.
- **Readable code** - maintainability matters

Why Tailwind CSS?
- **Utility-first** - rapid development, consistent design
- **No CSS bloat** - only ship what you use
- **Easy customization** - design system baked in
- **Modern aesthetic** - doesn't look like enterprise software

***

### Comparisons

Parker vs Kavita

Kavita is database-first. You can edit metadata in the UI, but it only changes the database. Your files stay unchanged. This is great if you want in-app editing, but your organizational work is locked in Kavita's database.

Parker is file-first. Metadata lives in your files. Use external tools to edit, Parker displays what's there. Your collection is portable.

**Choose Kavita if**: You want all-in-one editing and don't care about file portability

**Choose Parker if**: You want your files to be self-contained and portable

***

Parker vs Komga

Komga (like Kavita) is database-first with in-app metadata editing. It has broader format support and more features, but shares the same database-lock-in issue.

Parker is more focused (comics only) and file-first. Fewer features, but stronger identity and portable collections.

**Choose Komga if**: You want maximum features and format support

**Choose Parker if**: You want focus, performance, and file portability

***

Parker vs Ubooquity

Ubooquity hasn't been updated in years. It works, but it's showing its age in both performance and UI.

Parker is actively developed with modern tech, better performance, and a polished interface.

**Choose Ubooquity if**: You need something extremely stable that never changes

**Choose Parker if**: You want active development and modern features

***

### The Bottom Line

Parker is for people who believe their comic collection should be more than a pile of files locked to one application.

If you've ever:
- Lost metadata in a database corruption
- Wanted to try a new server but didn't want to start over
- Wished your organizational work traveled with your files
- Felt frustrated by ugly, clunky interfaces

...then Parker might be for you.

Parker won't try to be everything. It won't let you click "Edit" and change metadata that only lives in a database. It won't support every format under the sun.

But what it does - managing comic collections with beautiful UI, excellent performance, and file integrity - it does exceptionally well.

***

### Try Parker

Parker is open source and free. Give it a try, and if it fits your workflow, welcome aboard.

And if it doesn't? That's okay too. Use what works for you. Parker isn't for everyone, and that's by design.


