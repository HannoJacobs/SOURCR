# Changelog

## 1.45

- Remove the SOURCR tooltip from the macOS menu bar icon. The app label could remain on the desktop after the panel was closed and require another open-and-close cycle to clear it.
- The old label was registered directly on the AppKit status button. The button now opens the panel without registering hover text that macOS could leave on screen after the pointer moves away.
- Assign the icon the explicit accessibility label SOURCR. Screen readers and accessibility tools can continue to identify the menu bar control while the app is closed or in the background.
- The existing menu bar icon continues to open the repository panel on a click. The button’s target, action and mouse events stay with the existing status panel controller.
- Full branch names can still appear when hovering over shortened names inside an open panel. That help belongs to the branch row and is independent of the old app label on the global menu bar.
- The panel still supports anchoring, pinning, and floating. This fix adds no special open or close sequence and makes no changes to the pointer tracking used inside the panel.
- This release changes only how the status button identifies itself. Existing repository viewing, PR review and the read-only local state endpoint remain available through their usual controls.
- Both bundle version fields advance to 1.45. Delivery uses the existing local tests, signed DMG packaging and installation scripts, and the installed copy reports its build from /Applications/SOURCR.app.

## 1.44

- Add a rich HTML report at `/state.html`. Open the URL directly in a browser or pass the response body to a client that can render an inline HTML preview.
- Accept `format=html` through the existing format query option. The HTML report observes the same repository filter, view, refresh mode, and source limits as the other formats.
- Group watched GitHub repositories into accordions that use the panel's expansion state. Each expanded repository shows branch status, default branch, ahead and behind counts, and links for visible PR badges.
- List running and failed workflows under their branches, with the elapsed time and links to GitHub. Expand workflow jobs and their steps for more detail, and open completed workflow history separately.
- Show branches hidden by the panel under their own disclosure. Each hidden branch retains its recorded status and the reason it is hidden.
- Show local changes and selected PR review files in expandable rows. When the report includes a patch or file contents, the file row opens to a scrollable source block and shows any truncation or availability note.
- Build the document from the existing report snapshot. The HTML includes its own styles and uses browser disclosure controls, so it can render offline once fetched.
- Escape repository and workflow text in HTML and link only to HTTPS GitHub destinations. The HTML response adds a restrictive content policy while the endpoint continues to use its loopback and request checks.

## 1.43

- Reveal the full branch name after a one-second hover. The name remains shortened to fit its column in the branch list, while a separate tooltip provides the complete text without widening the row or moving the workflow and PR badges.
- Keep branch-name hover tracking active while another application has focus. A detached or pinned SOURCR panel can show its branch names without requiring an initial click to activate the window.
- Handle branch-name clicks in the native label and explicitly accept the first mouse click. Clicking a branch name once opens or closes its completed workflow results, including when SOURCR was left floating above another application.
- Accept first clicks in the panel's hosting view and allow ordinary macOS help to appear while the app is inactive. These settings support the branch list's existing controls alongside the dedicated branch-name tooltip.
- Open a pull request directly in the default browser on Command-click. The PR badge uses a Command-specific gesture so opening GitHub consumes that click and keeps the ordinary in-app review action separate.
- Retain normal PR badge clicks for the native diff popover. Activate SOURCR and make the panel key before opening that transient view; keep the existing context menu available and include the Command-click shortcut in the badge's help.
- Cancel pending branch-name tooltips on pointer exit, click, text replacement or view removal. Present the full name in a nonactivating, mouse-transparent child panel, wrapping long names and keeping its placement within the available display width.
- Add native regression coverage for the one-second delay, exit cancellation and first-click behavior. Verify that a non-key panel has no tooltip before the delay, then shows the full name without taking keyboard focus; check that one branch-name click invokes its action once.

## 1.42

- Match the top-to-bottom order of file sections in the continuous PR diff to the visible file tree. Reviewing files by scrolling now follows the same sequence as working down the sidebar instead of using GitHub’s response order.
- Keep directories ahead of files at each level of the tree. A changed file inside a nested folder appears in the diff before a sibling file outside that folder, matching the navigation layout already shown in the sidebar.
- Use the fully expanded file tree to construct the document rather than introducing a second path comparator. Both panes share the existing natural filename ordering, including numbered names such as tool2 before tool10.
- Preserve the original changed-file payloads while reordering their sections. Full-path headers, parsed patch lines, unavailable-patch notes and stable file identifiers continue to refer to the same GitHub files.
- Keep filtering and folder collapse scoped to navigation. They do not remove file sections from the continuous diff or change the underlying document order while a user searches or collapses the sidebar.
- Preserve native diff scrolling and file jumps through the existing measured table. Clicking a file still uses its full-path anchor, while scrolling continues to update the selected tree row from the visible diff section.
- Add regression coverage using the reported AGENTIC file paths, nested directories, root-level files and naturally sorted numeric names. Check forward and reversed API input, matching sidebar and document order, unique row identifiers and retained patch rows.
- Advance the app version and build to 1.42 for the Release archive and DMG. Verify the installed application against the reported PR after packaging, and publish the current package through the existing GitHub release download path.

## 1.41

- Recover a panel that AppKit still considers visible but that is absent from the current desktop. Clicking the menu bar item now checks the panel's active Space and occlusion state before deciding whether to hide it or bring it forward.
- Keep the normal click-to-close behavior for a visible panel on the active Space. A panel that is fully obscured, on an inactive Space, or belongs to a hidden application instead takes the show path so the click can restore access.
- Explicitly unhide and activate SOURCR when showing its panel. This gives the user's open or reopen request a foreground presentation step before the existing window ordering and keyboard-focus calls run.
- Order an already-visible panel out before showing it again when it is on an inactive Space. This refreshes its presentation through AppKit while retaining the existing panel and its hosted interface.
- Preserve the detached panel's saved position and the anchored panel's status-item placement. Screen clamping, panel sizing, pinning and detaching continue through the existing layout path when the panel is shown.
- Extend panel-show diagnostics with its active-Space membership, occlusion flag and frame. These values supplement the existing mode and keyboard-focus details; immediate occlusion values may precede WindowServer's display update.
- Verify the repaired local build through the installed application, a WindowServer onscreen-window query and a focus switch back to another app. The owner confirmed visibility; the precise earlier macOS display or Space transition remains unconfirmed.
- Keep the application a read-only source-control viewer and retain the existing refresh behavior when showing the panel. Advance the app version and build to 1.41 for the Release package and its corresponding GitHub download.

## 1.40

- Show a small light-grey PR reference such as `(#123)` immediately before each workflow's CI, CD or other kind badge. Keep the workflow name, elapsed time and status icon in their existing row, with the new reference sized to fit beside the badge.
- Read explicit pull request associations from GitHub's workflow-run API instead of inferring a PR from the branch's newest badge or parsing the workflow title. Runs with multiple explicit associations show their distinct PR numbers together in ascending order.
- Resolve missing associations with one batched commit query per repository. A merged PR must have the exact merge commit used by the run; feature-head matches require both the exact head commit and matching branch name. Unknown associations remain blank.
- Preserve the PR reference when opening or refreshing a workflow's job detail, and show the same compact label immediately before the kind badge in the detail header. Existing workflow selection, job steps and timing behavior remain available.
- Include each run's associated PR numbers in the agent endpoint's JSON and text reports, keeping the read-only report aligned with the visible board. Optional attribution failures leave workflow data available instead of hiding the repository's runs.
- Stabilize continuous PR diff scrolling with measured native table rows, fixed document geometry and reusable visible cells. Wrapped lines keep their measured heights while scrolling, avoiding the shifting estimates that could make files appear to jump or repeat.
- Keep file-tree jumps, repeated file clicks and resize anchoring aligned with the native viewport. Add enough trailing space for a short final file to reach the top, and retain selectable file headers, wrapped inline patches and permanent scrollbar gutters.
- Add regression coverage for explicit and absent PR associations, exact merge and branch-head matching, duplicate numbers and multiple PRs. Native scrolling coverage checks stable geometry, row reuse, repeated jumps and resizing; advance the app version and build to 1.40.

## 1.39

- Cache each PR's changed-file metadata, patches and parsed continuous diff document for the running app session. Reopening the same comparison immediately restores that data without another file download or parse.
- Separate the lifetime of the open popover from the lifetime of its request. Clicking away clears the visible review but leaves an in-flight load running, so its result is cached even if the popover was only open briefly.
- Reopening while the same PR is still loading joins the existing request. Multiple opens share one load rather than starting duplicate GitHub requests for the same comparison.
- Identify comparisons by the PR head commit, base commit and base branch name. Extend the existing branch metadata query with base identity; comments, titles, review activity and check-state updates do not invalidate a diff.
- When ordinary branch refresh discovers a changed comparison for the open PR, update its files through the same cache. A later visit to a closed PR uses its newly observed comparison identity to decide whether a reload is needed.
- Validate commit identities after downloading the file pages before caching the result. If commits changed during the download, retry against the new identity with a bounded retry count rather than caching pages across different comparisons.
- Scope cache entries to the repository, PR number and selected GitHub account. Protect cache replacement from an older load finishing after a newer revision, and retain the view's generation guards against stale visible results.
- Expose cache status and cached head/base identity in JSON and Markdown reports, with runtime cache-hit and completion diagnostics. Failed loads can be retried and do not become successful cache entries; advanced version and build to 1.39.

## 1.38

- Added a compact summary bar across the top of the PR diff popover, keeping the overall size of the change visible while browsing the file directory or scrolling through the continuous document.
- The bar shows how many files changed across the loaded PR, independently of the sidebar search or which folders are expanded. Filtering filenames no longer requires mentally reconstructing the overall scope.
- Shows the total number of line changes as additions plus deletions, alongside separate green additions and red deletions. This describes changed lines rather than implying a count of individual editing operations.
- Reads totals from GitHub's per-file change metadata, including files whose text patches are missing or truncated. The summary does not count only the lines currently rendered in the viewport.
- Keeps the summary outside both scroll views, so it remains at the top while the file tree and diff document scroll independently. The permanent scrollbar gutters continue to reserve their own content space.
- Withholds the numeric summary while a PR is loading or has failed, avoiding a temporary zero-change total. An empty successful PR can still show a zero-file summary above its existing empty-state message.
- Uses compact typography, grouped numeric counts, monospaced digits and an accessibility description containing the file, total-line, addition and deletion counts. The existing 3,000-file limit remains visible and the summary tooltip qualifies those as loaded-file totals.
- Exposes the same change summary in JSON and Markdown agent reports and logs the summary when it appears. Preserved inline wrapping, resize controls, pointer placement and click-away behavior; advanced version and build to 1.38.

## 1.37

- Made both vertical scrollbars in PR review permanent: the changed-file directory and the continuous diff document each retain their own visible scrollbar, including while the mouse is elsewhere.
- Switched these two panes to the native legacy scroller style. AppKit reserves a dedicated gutter beside the clip view, so the scrollbar track and thumb no longer float over filenames, line numbers or changed code.
- Disabled automatic scroller hiding for these panes. A file list or document that fits inside its viewport still keeps the gutter instead of changing its content width as files load or folders collapse.
- Kept scrolling vertical because PR code is always wrapped. No horizontal track is added, and the existing file-tree width and draggable divider continue to determine the space given to each pane.
- Applied the scroller policy only to the two PR scroll views through a native view inside their content. Other SOURCR scroll views and the Mac's system scrollbar preference retain their existing behavior.
- Reapply the pane policy when macOS announces a preferred-scroller-style change, so changing pointing devices or scrollbar preferences does not turn these specific scrollbars into transient overlays.
- Preserved the continuous all-file document, click-to-file navigation, scroll-linked highlight, folder disclosure, filename search, screen-capped resizing and click-away dismissal. Agent reports identify the permanent-gutter scrollbar policy as well.
- Added a native layout check for both long and short documents that verifies the visible scrollbar has positive width and does not intersect the content clip view. Runtime diagnostics record attachment of the permanent-gutter policy; advanced version and build to 1.37.

## 1.36

- Reduced the PR file-tree sidebar's default width from 320 to approximately 213 points, two-thirds of its previous width. The divider remains draggable, and reopening the review restores that narrower default.
- Made the sidebar divider easier to discover with a native left-right resize cursor, a nine-point drag target and an accent highlight on hover. Double-clicking restores its default width; native mouse handling keeps the divider responsive in the nonactivating panel.
- Fixed intermittent PR file-highlight drift by reading the native scroll view viewport and actual row frames when its scroll geometry or clip bounds change.
- Registered every diff header, note and line as a scroll target, preserving full file paths even when filenames or line numbers repeat.
- File highlighting now follows native scroll-geometry updates, with clip-view bounds observation on macOS 14 instead of cached SwiftUI geometry preferences or scroll-position bindings. This covers trackpad, scroller and accessibility scroll events.
- File-tree navigation jumps to a unique header target and resamples the actual viewport, keeping clicks and manual scrolling aligned. Repeated clicks still return to the file header.
- The file tree uses native scroll positioning too, so revealing a highlighted file can wait for its newly expanded parent folders to lay out.
- Row layout changes also trigger viewport sampling when the PR pane or sidebar is resized, including the screen-bounded 2× toggle.
- Kept the continuous wrapped inline document, collapsible folders, filename search, separate popover and click-away behavior. Agent reports retain the same selected-file source as the tree highlight, without issuing another document jump when that selection follows a manual scroll.
- Added real NSScrollView clip-bounds coverage for both directions, file boundaries and relayout, plus target-identity coverage across repeated basenames and line numbers; retained no-feedback and repeated-navigation coverage. Advanced version and build to 1.36.

## 1.35

- Raised the PR popover's default requested height from 650 to 975 points, making it up to 50 percent taller on displays with enough space. The existing screen cap still reserves margins for the native popover and keeps it inside the visible display.
- Updated the 2× request to double the new default height to 1,950 points. Actual width and height remain bounded by the main panel's display, and the 1× control restores the taller new default rather than the previous size.
- Replaced the single-selected-file diff area with one continuous vertical scroll through every loaded PR file. Scrolling down now reaches subsequent file diffs without requiring clicks in the file tree.
- Each file starts with its own full-path header, addition and deletion counts and any previous name for a rename. File boundaries remain distinct as you scroll, and every diff retains its original line numbers, hunk markers and wrapped inline additions and deletions.
- The left-hand tree now acts as navigation into that continuous document. Selecting a file scrolls its header to the top; selecting the same file again also jumps back to it after you have scrolled elsewhere. As the right side scrolls, the highlight follows the file at the top of the viewport, expands its parent folders and keeps its tree row in view.
- Built one flat row stream across file headers, notes and diff lines, rendered by a single lazy scroll view. PR patches are parsed once off the main actor after loading rather than reparsed every time a different file is selected.
- Files without text patches and partial patches retain their explanatory notes inside the stream. A binary or otherwise unavailable patch does not prevent scrolling on to the next file, and filename filtering and folder disclosure remain available in the sidebar.
- Agent reports identify the review layout as continuous and continue to include every loaded patch and the popover's actual dimensions. Added coverage for cross-file ordering, unique anchors, independent line numbers, unavailable patches and repeat-click navigation; advanced version/build to 1.35.

## 1.34

- PR review now opens in its own native macOS popover beside the SOURCR panel. It has a separate rounded surface, shadow and system pointer, so reviewing files no longer looks like one large window with a stretched branch column.
- Opening a PR leaves the main panel at its normal 320-point width and content-fitted height. PR selection and the popover's requested size are independent of the main panel's expanded local-diff or workflow-detail layout.
- The pointer is aligned with the clicked PR's row using the native view behind its badge. Its positioning rectangle spans the main panel at that row's height so the popover opens outside the branch list instead of covering it when space is on the left.
- The popover chooses the side with more available room on the main panel's display. Requested width and height are capped to that space with room for the system arrow and margins; AppKit handles positioning within the visible display.
- Native transient-popover behavior dismisses PR review when you interact elsewhere. The separate main panel continues to obey its existing menu-bar, pinned and detached-window rules, and closing the main panel also closes PR review.
- Removed the active branch row's blue line and the PR badge's extra selection tint. The popover pointer now supplies the visual connection to its source, while the badge retains its ordinary open, draft, merged or closed color.
- Kept wrapped inline diffs, filename search, collapsible folder navigation, the wider sidebar, the 2×/1× toggle and the bottom-corner resize grip inside the popover. Manual and doubled resizing now apply to that popover rather than the main SOURCR window.
- Agent reports identify PR presentation as a popover, report its opening side and actual content size, and still include the loaded files and patches. Replaced obsolete attached-pane click-boundary logic and tests with coverage proving that PR opening and doubling leave the main panel's height unchanged; advanced version/build to 1.34.

## 1.33

- Simplified PR review to a headerless diff surface. The duplicate PR number/title strip, Draft PR subtitle, close button, refresh icon and browser shortcut are no longer part of the viewer; the selected branch and PR badge supply the identity while the selected-file header retains its full path and change counts.
- PR changes now always render as wrapped inline diffs. The layout and wrapping controls are gone from PR review, while the separate local Diff mode keeps its own existing settings. Removed the unused PR side-by-side row payload and parsing work.
- Increased the default file-tree width from 260 to 320 points so more folder names remain visible. Directory disclosure, compact folder chains, filename search, end ellipses and the draggable sidebar divider remain available.
- Added a compact 2× button next to filename search. It requests twice the default panel width and height, expands toward the existing detail side and down from the same top edge, and caps both dimensions at the available screen edges. The 1× state returns to the default size.
- Added a bottom outer-corner grip for manual resizing of the entire PR view. Dragging changes width and height together without detaching the panel or moving the branch list; double-clicking the grip also toggles the doubled size.
- Clicking outside the PR detail area now collapses PR review. This includes clicks in another app and clicks elsewhere inside SOURCR; a deferred local mouse-up check lets the clicked control finish and guards the selection revision so opening another PR or workflow is not accidentally undone.
- Pinning, detaching and menu-bar anchoring keep their existing behavior. Click-away collapses PR details even while the main panel stays pinned or detached, and a blue leading accent and tinted badge make the active PR visible in the branch list.
- Agent reports reflect the forced inline/wrapped PR layout, requested doubled state, displayed width and height and sidebar width. Added sizing, click-boundary and window-mode preservation tests; updated README and advanced version/build to 1.33. SOURCR remains GET-only and read-only toward GitHub and git.

## 1.32

- Replaced the PR viewer's flat, two-line path list with a GitHub-style file tree after inspecting a real Files changed page. The sidebar now conveys where changes happened through folders and indentation instead of repeating and truncating every full path.
- Folder rows show blue folder icons and disclosure chevrons. Clicking a folder expands or collapses its descendants without changing the selected diff; nested folders keep their own collapse state as you explore the pull request.
- Compact directory chains such as .agents/skills or src/vs share one row when there is no branching between them, matching GitHub's directory navigation and leaving more width for the meaningful part of the path.
- File rows now show the filename by itself, on one line in the system font, with a document icon. Names use an ellipsis at the end when space runs out; middle truncation and the repeated status/addition/deletion line no longer obscure file identity.
- Increased the file tree's initial width and added a draggable split divider between the tree and the diff. You can give long folder or file names more room while the surrounding branch list stays anchored in its existing position.
- Filtering matches the full path and preserves the matching file's folder ancestry. Changing the filter expands the matching tree, empty results say No matching files, and disclosure controls remain usable while a filter is active.
- File selection still uses full paths internally, so two files with the same basename in different directories open the correct patches. Full paths remain available on hover and in the diff header; additions, deletions and rename details stay with the selected file.
- Agent reports now include the sidebar's filter and collapsed folder paths as well as the selected PR and file patches. Added tree tests for directory compression, nested indentation, identical basenames, selective collapse and filtering; advanced version and build to 1.32.

## 1.31

- Clicking a pull-request badge in Branches now opens its changed files inside SOURCR. Reviewing a PR no longer requires switching to the browser; the original GitHub page remains available from the Safari button and the badge context menu.
- Added a changed-file sidebar with path filtering, file status, green addition counts and red deletion counts. Selecting a file shows its patch with the original and new line numbers and blue hunk headers, using the same rendering model as local diffs.
- Added Inline and Side By Side controls directly above PR changes, together with the Wrap and No Wrap controls. Inline interleaves red removals and green additions; Side By Side pairs the old and new lines in equal columns.
- PR details use the existing side-aware expansion: a list near the left edge opens its detail to the right, while a list near the right edge opens to the left. Detail width now adapts to the available space so opening it does not slide the clicked list across the screen.
- PR file requests use the exact GitHub account configured for that repository, through the existing isolated credential environment. Requests are GET-only and paginated at 100 files per page, up to GitHub's documented limit of 3,000 files, which is labelled in the sidebar.
- Binary and other files for which GitHub omits a text patch show an explicit explanation. Incomplete patches show a warning, renamed files retain their previous path, and failures expose a Retry action rather than leaving a permanent loading message.
- Switching between a PR, a workflow or the Diff tab cancels the previous PR request and invalidates its generation, preventing a slow response from replacing the current selection. Refresh reloads the selected PR and Close restores the compact list.
- Agent reports include the active PR review, selected file, load and error state, file list and patches, so the read-only loopback endpoint continues to match the native panel. Updated README and advanced version and build to 1.31; SOURCR still never mutates git or GitHub state.

## 1.30

- Plain-text reports now mark source blocks with a random id chosen per report and stated at the top, as in [end diff a.txt id=1a2b3c4d]. A file containing a line that looks like the end of its own block can no longer pass the text after it off as report content.
- Control characters in metadata lines, including newlines in file names, are now replaced with a question mark in the text and Markdown formats. Git status now returns raw paths, so a crafted file name could otherwise have started what looked like a new report line. JSON keeps exact values.
- The report's opening line now says that paths, branch names, PR titles and workflow names are data rather than instructions, as well as diffs and file contents, because those fields also come from repositories and GitHub.
- A timed-out request now keeps its concurrency slot until its work has really finished, so repeated timeouts cannot pile up more than four reports in the background. The timeout also cancels that work, which stops further git calls and GitHub requests for it.
- GET /health is now answered even when all four request slots are busy, so an agent can tell a jammed endpoint from one that is not running.
- Added tests for forged block endings, newlines in file names, the held slot, and /health under load.
- The endpoint still has no token, by design for now, so any process on this Mac can read it. It remains GET and HEAD only, bound to loopback, and refuses browser requests.
- No change to the panel. Advanced version and build to 1.30; SOURCR still never changes a repository or GitHub.

## 1.29

- Added an agent endpoint at http://127.0.0.1:47615. Any agent on this Mac can call GET /state at any time and receive everything SOURCR knows as plain text, without opening the panel or reading the screen; devbox agents reach the same report with ssh mac curl.
- /state.md returns the same report as Markdown and /state.json returns every field as JSON. Markdown fences grow past any backticks in the source, so a diff of a Markdown file cannot break out of its block. GET /help documents the routes and options for the calling agent, and GET /health reports liveness and version.
- The report opens with a summary of what needs attention, then lists each Diff repository with its branch, head, changed and untracked files, git's own unified diffs and untracked file contents, followed by each GitHub repository with every branch, its divergence, PR, check state and workflow runs, with jobs and steps for running and failed runs, and finally the panel's own state.
- Reports stay current while the panel is hidden, when SOURCR stops polling. Local git is read live on every call; GitHub is refreshed on demand through the panel's own refresh, joining any fetch already in flight and reusing runs younger than 10 seconds and branch metadata younger than 45 seconds. refresh=cached skips GitHub and refresh=force fetches everything now.
- Added view, repo and diffs options to narrow a report. Default limits of 200 KB per file, 2 MB and 300 files per repository and 25 run details keep it digestible for an agent; anything cut says so in a Note line, and full=1 lifts the limits and adds jobs for every run. Binary files and untracked FIFOs are reported rather than read.
- The endpoint is read-only and local: it serves GET and HEAD only, binds to loopback, and refuses requests with a foreign Host, an Origin or a cross-site Sec-Fetch-Site, so neither another machine nor a web page can read source through it. It has no token, so any process on this Mac can read it. Requests are logged by path and option names, never content.
- Settings gains an Agent endpoint section showing the URL with a copy button, and a red message if another process holds the port. SOURCR keeps retrying every 5 seconds and recovers on its own once the port is free.
- Branches whose PR is merged at their current head are now hidden automatically in the Branches view; pushing a new commit brings them back. Repository header counts follow the same rule, so a hidden merged branch can no longer leave a red badge with no matching row.
- Hardened git access for both the report and the panel. Status now uses NUL-separated output, so paths with spaces or non-ASCII characters show real diffs, and renames diff as renames. Git runs with HOME so the global ignore file keeps ignored secrets out, with GIT_OPTIONAL_LOCKS=0 so polling cannot fail a concurrent commit on index.lock, and with literal pathspecs. Non-UTF-8 output is decoded lossily rather than blanking a whole status or diff, and a timed-out child now escalates to SIGKILL.
- A request that takes over 3 minutes answers HTTP 504 and frees its slot, and git work is limited to 30 seconds per repository by default. Malformed requests get an immediate 400. Parallel refreshes join rather than cancel each other, reports render off the main thread, and a narrowed report says what it left out instead of implying all is clear.
- Added tests for request parsing and guards, option parsing, live git reports in a temporary repository, size limits, board visibility, all three renderers, and a real socket server including an 8 MB reply and a busy port. Advanced version and build to 1.29; SOURCR still never changes a repository or GitHub.

## 1.28

- Made a single, current installation a hard release rule. AGENTS.md now has a One Installed Copy, Always Current section: /Applications/SOURCR.app is the only SOURCR on the Mac and always holds the newest build the owner has been shown, because SOURCR is launched from Spotlight.
- Added prune_and_assert_single_install to the shared release helpers. It deletes the local dev staging folder and queries Spotlight by the com.hannojacobs.SOURCR bundle ID, failing the run if any SOURCR.app other than /Applications/SOURCR.app is visible.
- install-release.sh now runs that check after its launch verification, so a full send cannot be reported complete while Spotlight could still open a stale copy such as an old dev build, a mounted DMG or a stray download.
- run-dev.sh runs the same check after installing each local build over /Applications/SOURCR.app, so day-to-day iteration also keeps exactly one copy on disk where Spotlight can find it.
- The check reports every stray path and asks for it to be removed or ejected instead of deleting unknown bundles automatically, keeping the safeguard from destroying anything it did not create.
- Verified the safeguard both ways before release: a temporary SOURCR.app placed in an indexed folder made the check fail with its path, and removing it let the check pass against the installed app alone.
- AGENTS.md also requires agents to run run-dev.sh after every change, never to show builds from .build, DerivedData or other folders, and to say plainly when /Applications holds an unreleased dev build rather than a shipped release.
- No app behaviour changed in this release; Branches, Diff, GitHub account handling and the read-only guarantees are identical to 1.27. Advanced version and build to 1.28 for the packaged, published and installed verification.

## 1.27

- Added a link icon at the far right of every Branches repository header. One click opens that repository's GitHub All branches page in the default browser, while the rest of the header still expands and collapses the repository.
- Added a drag grip to the left of each Branches repository header's disclosure arrow. Dragging it shows a floating header preview and an accent insertion line, and releasing saves the new repository order; the Diff list now shares the same reorder component instead of carrying its own copy.
- Removed the panel's fixed 560-point height cap. Content now grows down to the bottom of the display before scrolling, and the list shrinks to the window when the screen limits it so the last repository stays reachable.
- The workflow pill now appears only after every workflow on a branch has finished, showing a green tick or red cross with the completed count. While anything runs it is hidden, because each running workflow already shows its own orange spinner, which removes the duplicate spinners per branch.
- Moved the behind | ahead graph onto the branch-name line in a narrower right-anchored column before the pills, removing the empty band between a branch and its first running workflow. Rows without divergence, including the default branch, give that width back to the name.
- Removed the orange leading bar and the vertical guide line beside workflow runs, and aligned workflow rows flush left with the branch name for a calmer list.
- run-dev.sh now installs each local build over /Applications/SOURCR.app and removes its staging copy, so Spotlight and Finder always open the most recent build and no second SOURCR is left on the Mac between releases.
- Updated README for the header link, reorder grip, screen-height panel and finished-only workflow pill. Advanced version and build to 1.27; SOURCR remains strictly read-only and never changes branches, commits or GitHub state.

## 1.26

- Redesigned the Branches row so it is easier to scan. The branch name now owns the first line with the workflow pill and pull-request badge in fixed, top-aligned columns, and thin dividers separate neighbouring branches instead of leaving rows to run together.
- Added an orange leading bar and an orange progress ring to every branch with CI/CD running, restoring the at-a-glance running indicator lost when the Actions board merged into Branches. Failures keep the existing red cross; repository headers again show orange running and red failed counts or a green tick, and no longer show a grey branch count.
- Combined branch check status and the completed-workflow toggle into one state-tinted pill showing the status icon and number of completed workflows. Clicking anywhere on a branch row now reveals or hides its workflow runs, replacing the long Show completed workflows text button.
- Replaced the arrow divergence badge with GitHub's behind | ahead graph: counts either side of a centre rule with grey bars scaled against the most diverged visible branch. The graph sits on the second line beneath the pills, and the default branch omits it.
- Branch names now truncate at the end rather than the middle and use the space freed by moving divergence and removing the commit-age line, showing at least half again as many characters before truncation. Branch links moved to the row's context menu as Open branch on GitHub, alongside Hide until updated.
- Gave the pull-request badge a fixed column wide enough for five-digit PR numbers on a single line, so it no longer wraps or overlaps the workflow pill. Workflow lines under a branch are tied to it by a faint vertical guide.
- The workflow and diff detail pane now opens towards whichever side of the display has more room around the list column. A panel parked near the left edge expands to the right so the clicked list stays in place; the side is chosen once per expansion so dragging never flips it, and ties keep the previous leftward behaviour.
- GitHub tokens are now read for the exact configured account with read-only gh auth token --user and cached in memory for the session. SOURCR no longer reads its own Keychain copy on every launch, which stopped repeated Keychain password prompts after each rebuild or release; tokens pasted with + remain stored in SOURCR's Keychain item as the fallback.
- Added run-dev.sh for local iteration: it builds the working tree, signs with a stable local identity, replaces the running SOURCR and opens the panel without packaging or installing. Added detail-pane side tests, updated README and diagnostics, and advanced version and build to 1.26; SOURCR remains strictly read-only.

## 1.25

- Put running and failed workflow rows directly beneath their branch, before any disclosure control. The normal branch view immediately exposes activity that needs attention, using the same representative-run selection and live timers as the former Actions board.
- Changed the optional disclosure to Show completed workflows, with a count of only the remaining finished results. Expanding it adds successful, cancelled, skipped, and other completed results without duplicating the running or failed rows already on screen.
- Removed the generic Show workflows wording and its position above active results. Branches without additional completed workflows have no extra disclosure button, while each visible run continues to open its job and step details with a single click.
- Added Hide until updated to the context menu on every pull-request badge. Dismissing an old closed PR removes only its badge from SOURCR, leaving its branch, checks, divergence, and workflow activity available for inspection.
- Persisted dismissed PR revisions using the GitHub pull-request URL and an observed revision fingerprint. The same PR stays hidden after refresh, relaunch, or watch recreation, and a different PR number or repository remains independently visible.
- Extended read-only PR metadata with GitHub's updated timestamp and head commit ID. A remote update, head change, title edit, or state change makes a dismissed badge eligible to appear again, without modifying or deleting the pull request on GitHub.
- Added focused persistence and reappearance coverage for unchanged PRs, changed timestamps, new heads, renamed titles, reopened PRs, distinct repository URLs, and different pull-request numbers. Retained the existing branch, workflow exclusion, and mode-migration checks.
- Preserved the two-icon Branches and Diff header, default-branch-first ordering, branch pagination, browser links, uniform row backgrounds, and read-only repository behavior. Advanced the application version and build to 1.25 for the packaged release and installed verification.

## 1.24

- Combined GitHub Actions activity into the Branches view. Each watched repository now has one branch list containing branch metadata and its workflow activity, so checking divergence and investigating CI no longer requires switching between two boards.
- Removed the separate Actions icon and view. The header now offers Branches followed by Diff, retaining icon tooltips and accessible names. Saved Actions selections migrate to Branches on launch while repository URLs, account bindings, and workflow exclusions remain available.
- Running and failed workflows appear immediately beneath their branch with status icons and live elapsed durations. A Show workflows disclosure reveals the remaining latest workflow results, and Hide workflows returns to the compact attention-only display.
- Kept workflow selection connected to the existing detail pane. Clicking a run opens its read-only job and step details to the left; selecting it again closes the detail pane, just as it did from the former Actions board.
- Preserved per-run Remove exclusions in the combined list and its workflow status. Exclusions are applied after representative run selection so hiding a recent failure does not resurrect an older attempt of the same workflow.
- Retained default-branch-first ordering, newest-commit ordering for other branches, ten-at-a-time Show more pagination, and Hide until updated. Branch and pull-request links continue to open through the Mac's default browser, and rows keep their uniform backgrounds and centred status badges.
- Retained workflow-derived branch rows when GitHub branch metadata cannot be fetched, allowing available CI activity to remain inspectable during partial API failures. Repository heading context menus open all branches on GitHub or remove the local watch.
- Removed the obsolete standalone board and activity-window controls from navigation and settings. Added a regression check for the two-mode order and migration from saved Actions mode, and advanced app version and build to 1.24 for packaging, publication, and installed verification.

## 1.23

- Removed the alternating grey backgrounds introduced in 1.22 at the owner's request. Every branch returns to the same resting background within its repository accordion, without zebra striping.
- Kept the check status, behind/ahead counts, and pull-request badge vertically centred beside the branch name and timestamp. The alignment improvement from 1.22 remains in the compact branch layout.
- Retained the existing pointer hover highlight on each branch row. A row highlights while hovered and returns to the shared resting appearance when the pointer leaves it.
- Removed the stripe-parity input from branch rows and returned list rendering to direct branch identities. Hiding a branch or showing another page no longer computes or changes any alternating background state.
- Preserved default-branch-first ordering and newest-commit ordering for the remaining branches. The initial ten-row limit and Show more pagination continue to operate separately for each watched repository.
- Preserved Hide until updated and its persisted commit-head exclusions. Removing the visual striping does not change which branches are watched or when a hidden branch reappears after its head changes.
- Preserved branch and pull-request links opening in the Mac's default browser, along with the Branches, Actions, Diff icon order. No repository, account, browser, or remote Git state is changed by this presentation update.
- Updated current-feature documentation and installed-view diagnostics to report uniform branch backgrounds with centred status alignment. Advanced app version and build to 1.23 for the packaged and installed release.

## 1.22

- Added alternating grey backgrounds to the Branches list so neighbouring branches are easier to distinguish when scanning a repository with many similarly named feature branches.
- Applied the shading to the complete branch row, including its name, last-commit timestamp, check status, behind/ahead counts, and pull-request badge. The two text lines now read as one visual unit.
- Moved the check status, divergence counts, and pull-request badge into a vertically centred trailing group beside the branch name and timestamp, rather than aligning the group only with the timestamp line.
- Kept the name and timestamp in a leading text column. Long branch names truncate in the middle while the trailing status group keeps its natural width and remains readable within SOURCR's compact panel.
- Used an appearance-adaptive neutral tint for the alternating background. Hover feedback adds a separate highlight so both shaded and unshaded branches continue to acknowledge pointer movement.
- Computed stripe parity from the visible branch order within each repository. Hiding a branch or revealing another page maintains alternating rows without leaving shading attached to old branch identities.
- Retained default-branch-first ordering, ten-at-a-time pagination, Hide until updated, and branch and PR links opening in the Mac's default browser. This release changes presentation rather than remote branch state.
- Added installed-view diagnostics for alternating rows and centred status alignment. Advanced version and build metadata to 1.22 for the Release app, packaged DMG, GitHub release, and installed application.

## 1.21

- Added a dedicated Branches view alongside Actions and Diff so remote branch inventory can be checked across the watched GitHub repositories without leaving SOURCR. Branches and Actions use the same saved repository and account bindings.
- Replaced the mode selector words with branch, play-circle, and document icons, ordered Branches, Actions, Diff from left to right. Each icon retains a hover tooltip and an accessible name.
- The default branch is pinned first; remaining branches are sorted by latest commit date, with a stable name tie-breaker. Each repository initially shows ten visible branches; Show more reveals the next ten without applying the Actions activity-window filter.
- Each compact branch row shows the branch name, relative last-commit time, current-head check status, behind/ahead counts against the repository default branch, and the latest associated pull request when one exists.
- Added Hide until updated to the branch context menu. The local exclusion stores the observed commit ID against the GitHub repository and branch name, persists across relaunches, and stops hiding the branch as soon as its head changes. No remote branch is deleted or modified.
- Branch-name and pull-request clicks open the exact GitHub branch or pull-request URL in the Mac’s default browser, using its existing website session. SOURCR keeps its compact board visible and does not embed a second browser or pass API credentials to web requests.
- Branch metadata now includes the exact head commit ID and GitHub check rollup. The branch listing follows all remote pages, resolves divergence in bounded batches, and looks up pull requests by branch so expanded older rows retain useful metadata.
- Added focused tests for hidden-head persistence, repository isolation, changed-head reappearance even with an older commit timestamp, and check-rollup mapping. Existing Diff and Actions regression checks remain part of the release test suite.

## 1.20

- Added a Remove action to the context menu of every Actions workflow row. Right-click a failed, running, or expanded completed run to exclude that individual GitHub run from the local SOURCR board immediately.
- Removed runs no longer contribute to branch status or the repository's running and failed badges. An abandoned failure can be dismissed so main reflects the remaining workflows rather than carrying a stale failure indefinitely.
- Persisted exclusions in local app preferences, using the normalized GitHub owner/repository and run database ID. Refreshes, app relaunches, Mac restarts, and removing then re-adding a watched repository retain the decision independently of the watch's UUID.
- Kept exclusions specific to one GitHub run, including subsequent attempts of that same run ID. New runs of the workflow remain eligible for display and health calculation; removing a failure does not disable monitoring for future failures.
- Applied exclusions after choosing each workflow's board representatives. Removing the latest completed failure does not promote an older historical failure into its place, and removing one active run leaves other active runs visible.
- Removing the currently selected run closes its detail pane, cancels the outstanding job-detail request, and invalidates its response. Polling retains the original read-only snapshot while applying exclusions whenever the board is calculated.
- Added regression coverage for historical failure resurrection, remaining successful workflows, idle state when all results are excluded, independent active runs, future failures, repository isolation, and persistence across preference reload and replacement watch identities.
- Added installed-app diagnostics recording removed run IDs, their exclusion from visible rows, and remaining failed/running branch counts. Advanced the version and build to 1.20; GitHub run history and all existing read-only Git operations remain unchanged.

## 1.19

- Fixed the Actions board hiding an active rerun behind a newer-created successful run of the same workflow. The repository and branch could previously show green even while the polled GitHub response already contained running work.
- Workflow grouping now keeps every active run on each branch. Concurrent runs of the same workflow remain available as separate selectable rows, and a later successful run cannot erase an older run that is still in progress or queued.
- When no run is active, the board chooses the most recently started attempt. GitHub preserves a workflow run's original creation date when it is rerun, so the original date no longer decides which completed result represents that workflow.
- The latest-attempt comparison falls back to creation time when the start timestamp is unavailable, preserving the existing timestamp validation and elapsed-duration behavior. Run identity and detail selection continue to use the repository and GitHub database ID.
- Active runs on existing branches remain visible even when their timestamps fall outside the selected branch activity window. The activity cutoff continues to hide old completed branch history, and deleted remote branches retain their existing removal behavior.
- Added regression tests for an older-created run on attempt two competing with a newer green run, both input orders, multiple active runs of one workflow, long-running work beyond the activity window, rerun completion, and a subsequent fresh run superseding it.
- Fixed completed workflow rows shuffling on refresh when several runs share a timestamp. Expanded rows and the running/failed rows now share the latest-attempt ordering with a stable database-ID tie-breaker; regression tests repeatedly reorder identical input to verify positions remain consistent.
- Added installed-app diagnostics for the board's visible active run IDs, attempt numbers, statuses and running-branch count. These distinguish work fetched from GitHub from work actually retained for display without logging credentials or workflow payloads.
- Advanced version and build to 1.19 and updated the Actions documentation to describe active runs and completed attempts. The fix retains the existing read-only GitHub polling, account isolation, local Diff behavior and repository settings.

## 1.18

- Added a GitHub account picker to the Actions repository editor. Each watched repository stores its own explicit account choice, including when an existing watch is edited, and restores it after app relaunches and Mac restarts. Older watches ask for a choice rather than silently adopting the globally active account.
- Added a + connection flow with a secure personal access token field. SOURCR verifies the token against GitHub before storing it under its own Keychain service; only the verified account name is saved in app preferences. The same flow can replace an expired credential for that account.
- Existing GitHub CLI account names are available in the picker. On explicit selection SOURCR reads that named account’s credential, checks that it belongs to the intended login and saves an independent copy for its own requests. Importing never logs in, switches the active account or rewrites CLI credentials.
- Every workflow, job-detail, branch, divergence and pull-request request now uses the repository’s selected credential. Child processes receive a clean environment and a SOURCR-specific CLI configuration directory, excluding inherited tokens, host overrides and debug flags.
- Missing credentials fail with an instruction to choose or reconnect the repository’s account. SOURCR never falls back to the global CLI account. Rebinding a repository clears its cached runs and detail and invalidates pending requests so an older account’s response cannot repopulate the view.
- Kept account tokens out of preferences, command arguments and diagnostics. CLI credential import captures its secret output in memory; normal GitHub error text redacts the selected token before reaching the UI or app logs.
- Added regression coverage for account binding persistence, backward-compatible watch decoding, preservation during remote migration, subprocess isolation and missing-account failures. Existing Diff operations remain read-only and account connections do not modify Git settings or other projects.
- Advanced app version and build to 1.18. Updated setup documentation with account selection, token permissions, credential replacement and the distinction between SOURCR’s account choice and the browser’s separate login for external links.



## 1.17

- SOURCR now keeps its release archive and signed app in `build-release.noindex`. The app remains available to the normal installer while the build folder is excluded from Spotlight, preventing build products from appearing beside the installed app as extra launch choices.
- Packaging and installation continue to share `release-common.sh` as the source of their paths. Both scripts now resolve the retained signed app from the excluded directory, so an installer cannot silently pick up a previous bundle from the old build location.
- DMG staging is also inside the excluded build directory while packaging is running. The final disk-image file keeps its existing name and repository-root location, and its app name, Applications shortcut and normal drag-to-install contents retain their contracts.
- The packaging script installs an exit cleanup for `dmg-staging`. That temporary folder and its second app copy are removed on a successful package or on a failed build, signature verification, staging copy or disk-image creation; the signed app needed for installation is retained.
- Cleanup captures the original failure status before attempting removal, so callers still receive the actual build or packaging failure. A removal failure after otherwise successful packaging is reported and returns a nonzero status rather than claiming all cleanup completed.
- The generated build path is explicitly ignored by Git. Retained archives, signed app bundles and intermediate products stay outside source control, without broad changes to macOS Spotlight preferences, indexing state, application settings or user data locations.
- SOURCR keeps its existing read-only Diff and Actions behavior, saved watches, polling and GitHub links. This release only changes build and packaging artifact handling; no git-mutating capability or new application-side data operation is introduced.
- App version and build advance together to 1.17 to identify this release. Installation still uses the existing signature checks and requires a fresh launch log with the expected version, build and `/Applications/SOURCR.app` bundle path; the app UI and its saved preferences are unchanged.

## 1.16

- Added a visible GitHub link button at the right edge of each Actions repository header. Opening a repository's branch list now takes one direct click from the board instead of requiring a context-menu action.
- The button uses the standard chain-link symbol in blue, with a semibold 13pt icon and the same padded click target, so it reads as a link without adding a box around the symbol.
- The link opens the repository's /branches/all page, selecting GitHub's All view so the default branch and the other branches are available together. It uses the saved GitHub repository reference and requires no local checkout.
- Actions headings now use the repository's actual GitHub name: PPA-Wrapper replaces the saved Practice-Partner-Agent label, practice-agent-ui replaces cards-ui, and Experiments replaces ilab_experiments.
- Removed the secondary owner/repository text from Actions headers. The heading is a single repository name, leaving more room for the live running/failed badges and the new navigation button.
- Kept the link and accordion controls separate. Clicking the repository name or chevron still expands/collapses its branch rows; clicking the external-link icon opens GitHub without selecting or collapsing the repository.
- The navigation button includes pressed feedback, a tooltip containing the full owner/repository and All-branches destination, and an accessible label describing the action. Repositories awaiting a repaired GitHub link retain their prior label for identification and do not expose a misleading destination.
- Actions Settings also displays the GitHub repository name as its heading, while retaining the owner/repository reference underneath for identification. Existing saved IDs, order and collapse state remain intact; Diff keeps its local repository names and paths.
- Updated the repository context menu to open the same All-branches page as the new visible button. Existing per-branch links, pull request links, run details, polling cadence and activity-window filtering retain their behavior.
- Successful Actions refresh diagnostics record the exact repository title and branches URL shared with the rendered header. These provide installed-build evidence that the requested remote name and destination are in use.
- Packaging: version/build1.16, SOURCR.dmg on GitHub release v1.16, current local Release artifacts, and /Applications/SOURCR.app installation and relaunch with concrete version/path/Actions metadata proof.

## 1.15

- Actions now watches GitHub repositories directly. Moving or deleting a local checkout no longer interrupts CI/CD status, branch activity, divergence, pull request links, or workflow inspection once the GitHub reference is saved.
- Replaced the Actions folder picker with a repository field in Actions Settings. Paste a GitHub repository URL, an SSH origin URL, or owner/repo; the Actions header's Add button opens this form without asking for a local directory.
- The borderless accessory panel now permits keyboard focus and becomes key when opened so the repository field supports typing, paste, and Return while retaining its nonactivating window style. Its accessible window title is SOURCR.
- Each Actions entry persists its GitHub owner and repository name alongside a canonical GitHub URL. Both list polling and selected-run job/step detail use that saved reference and never inspect a local origin during refresh.
- Existing folder-based watches migrate once when their origin is still available. Conversion retains their UUID, display name, list position, and expansion state; the independent Diff entry keeps its original local path.
- Watches whose folders were already removed stay visible with a clear instruction to set the GitHub link in Actions Settings. A pencil button can repair the link or update an existing watch without removing and recreating its identity.
- Repository entry validates the GitHub host and repository path, rejecting malformed links and GitHub subpages that could otherwise select the wrong owner/repository. HTTPS and SSH forms remain supported, including existing GitHub SSH host aliases, and duplicate watches are rejected regardless of capitalization.
- Actions repository headers show the saved owner/repository, and their context menu opens the repository on GitHub. Local Finder navigation remains available in Diff, whose local watch and read-only git behavior are unchanged.
- Editing or removing a remote watch invalidates its in-flight Actions requests so a late response cannot restore obsolete data. Successful refresh and detail diagnostics record the GitHub source for installed-app verification.
- Added regression coverage for legacy preference decoding, stable identity through conversion, saved origin references surviving deletion of a real temporary checkout, accepted URL/SSH/slug inputs, and invalid or ambiguous repository links.
- Packaging: version and build are 1.15. The full-send release publishes SOURCR.dmg on GitHub release v1.15 and installs the current build to /Applications/SOURCR.app with launch and remote-Actions behavior evidence.

## 1.14

- Fixed an empty "SOURCR Settings" window appearing on screen. SOURCR was started through the SwiftUI `App` lifecycle, which requires at least one scene, and the only scene it declared was an empty `Settings { EmptyView() }` placeholder kept just to satisfy that requirement. Whenever macOS reopened the running app (launching it again from Finder, Spotlight, `open -a`, or a login item firing while it was already running), SwiftUI presented that placeholder as a large blank, titled window behind the menu-bar panel.
- Root cause: the placeholder scene was never meant to be shown, but SwiftUI treats it as the app's one real window. Nothing in SOURCR ever opened it on purpose; the reopen path alone was enough.
- SOURCR now starts from a plain AppKit `main.swift` (`NSApplication.shared.run()` with the existing `SOURCRAppDelegate`) and declares no SwiftUI scene at all, so there is no window that can surface. `SOURCRApp.swift` is deleted. The status item, the panel, and every SwiftUI view inside the panel are unchanged; the in-panel Settings view is a normal SwiftUI view and keeps working.
- Kept keyboard shortcuts working: the SwiftUI lifecycle used to install a hidden main menu, and key equivalents such as ⌘C, ⌘V, ⌘X, ⌘Z, ⇧⌘Z, ⌘A and ⌘Q are dispatched through that menu. `main.swift` now installs an equivalent hidden menu (app menu with Quit, plus an Edit menu with Undo, Redo, Cut, Copy, Paste and Select All), so text editing and copying behave exactly as before.
- SOURCR stays read-only; nothing in the change touches git, diffs or the Actions board. Copying selected diff or log text keeps its ⌘C shortcut through the hidden Edit menu.
- `install-release.sh` no longer requires ripgrep (`rg`), which is not installed on this Mac and made the installer stop before installing anything. The launch-log verification now uses the built-in `grep -E` with the same pattern, so the required evidence line (`applicationDidFinishLaunching ... version=X build=Y bundlePath=/Applications/SOURCR.app`) is still enforced.
- The same fix (plain AppKit entry point, hidden Edit menu, grep instead of rg) was made in the menu-bar app template these apps come from, and in the new sibling app LIMTR, so the bug does not come back in future apps.
- Verified locally: the build passes, the installed app launches from `/Applications/SOURCR.app`, and reopening the already-running app no longer produces any window other than the menu-bar panel.
- Packaging / full-send: bump CFBundle version from `1.13` to `1.14`, ship `SOURCR.dmg` on GitHub release `v1.14`, and reinstall `/Applications/SOURCR.app` with launch-log proof for version/build `1.14`.

## 1.13

- Fixed a detached panel vanishing for good after a monitor was unplugged: detach the panel, park it on an external display, pull the HDMI cable, and the window was gone — invisible, unreachable, and still gone after quitting and relaunching, because the stranded position was persisted.
- Root cause: the detached position is stored as raw global screen coordinates and was never validated against the displays actually connected. `applyFrame` fell back to the menu-bar screen when the corner was on no display, but only clamped `origin.x` and the bottom edge — never the top — so a position from a monitor arranged above (or taller than) the laptop stayed off-screen. Nothing reacted to a display disconnecting either.
- New `DetachedPlacement.resolve` is the single placement rule for detached mode: it picks the connected display under the panel's fixed corner, otherwise the nearest remaining display (so with three monitors the panel lands next to the one that was unplugged, not always on the laptop), and clamps the corner so at least a collapsed panel's footprint is visible on it.
- Every detached `applyFrame` goes through that rule. When it has to move the panel, the corrected position replaces the saved one in `UserDefaults`, so a stale position can never survive a relaunch; the diagnostics log records the before/after coordinates.
- SOURCR now observes `NSApplication.didChangeScreenParametersNotification`: plugging, unplugging or rearranging displays re-places an open panel immediately — detached panels are rescued, and an anchored panel re-reads the status item's current display instead of keeping a stale `visibleFrame`.
- `applyFrame` also clamps the top edge (`origin.y + height ≤ visibleFrame.maxY`) in both window modes, closing the vertical gap the old clamp left.
- Verified live against a real stranded state on this Mac: saved detached corner `(323, 1410)` on a laptop whose visible frame tops out at 949pt; the fixed build logged the rescue, placed the panel at `(328, 949)` on the built-in display and persisted it.
- Added `DetachedPlacementTests` covering an unplugged right-hand monitor, a monitor above (x in range, so an x-only clamp would leave it invisible), a left monitor with negative coordinates, nearest-display selection across three displays, keeping a valid position untouched, and the no-display case.
- Removed the Quit footer from the bottom of the panel: it was a full-width bar holding a single button and cost ~32pt of every panel's height. The list now runs to the bottom edge, and `SOURCRLayout.chromeHeight` drops from 72 to 40 (header bar + divider) so content-fit panel heights shrink by the same amount instead of leaving a blank band.
- Quit now lives at the end of Settings (both Diff and Actions settings) as a destructive **Quit SOURCR** row, below About.
- Packaging / full-send: bump CFBundle version to `1.13`, ship `SOURCR.dmg` on GitHub release `v1.13`, and reinstall `/Applications/SOURCR.app` with launch-log proof for version/build `1.13`.

## 1.12

- Actions is now a **branch board**, not a workflow-run list: one row per branch showing how far it has diverged from the default branch (behind ↓ / ahead ↑), its open pull request, and a single collapsed check state — the glance that previously required keeping GitHub's Branches page open in a browser tab.
- Applied the noise rule throughout: workflows that already passed no longer get a row. A branch where everything is green collapses to one tick. Only runs that are **still going** (with a live ticking timer) or that **failed** (with how long they ran before dying) earn a line of their own; the passing runs stay one disclosure click away, and the repo header shows a running/failed count or a single tick.
- Branches with no commit and no workflow run inside the activity window are hidden entirely — the board stays about work actually in flight. The window defaults to 1 day and is settable to 1d / 3d / 7d / All under Actions Settings → Board.
- Branch metadata comes from one paginated GraphQL round trip per repo (heads + last commit + open PR), followed by one aliased `compare` query for the 30 most recently committed branches. Pagination matters: a watched repo here carries 129 branches, and GitHub's `TAG_COMMIT_DATE` ref ordering does **not** actually order branch heads by commit date, so a single unpaginated page could silently drop a branch worked on minutes ago.
- Divergence is resolved from the default branch outward, so `aheadBy`/`behindBy` read exactly as GitHub's Branches page labels them; branches outside the divergence window report divergence as *unknown* rather than drawing a misleading `0`. If the branch query fails outright (SAML, scopes, network), the board still renders rows derived from workflow runs instead of going blank.
- Runs are now deduplicated per **(branch, workflow)** rather than per workflow name — CI on `develop` and CI on a feature branch are different rows — and the run list window grew from 20 to 50 so a busy repo cannot starve quieter branches of their status.
- Branch metadata polls on its own 45s cadence rather than the 10s run poll: divergence and PR state change on a push, not second-to-second, and each repo costs a GraphQL round trip. Manual refresh and opening the panel always force a fresh branch fetch.
- New third window mode: **drag the panel off the menu bar to detach it.** The empty space in the header is now a title bar — drag it to move the window, drag more than 8pt while anchored to tear it off, or double-click to toggle. A detached panel floats above every other app, never auto-dismisses, and remembers its position across hide/show and across launches.
- Detach is implemented with an AppKit drag surface behind the SwiftUI header controls (not a `DragGesture`): the panel is a `.nonactivatingPanel`, so dragging must work without the app ever becoming active, and the window tracks the cursor 1:1 in screen coordinates. Detached windows also drop `.transient` from their collection behaviour so they no longer vanish in Mission Control.
- Both window modes share one geometry rule — fixed right edge, fixed top, detail pane expanding leftward — so detaching, reattaching and expanding never make the content jump sideways. The pin control hides while detached rather than sitting there inert.
- Fixed the header segmented pickers rendering one character per line: the new drag strip claimed `maxWidth: .infinity` as a sibling of the `Diff | Actions` toggle in a 320pt header and starved it to zero width. The toggle now takes its natural width (`fixedSize` + `layoutPriority(1)`) and the drag strip yields the remainder (`layoutPriority(-1)`, `minWidth: 0`); every segmented label also carries `lineLimit(1).fixedSize()` so no picker can wrap per-character under width pressure again.
- Fixed the header swallowing the window's spare height: `PanelDragHandle` is an `NSViewRepresentable`, and one without an `intrinsicContentSize` is greedy in *both* axes. Opening a detail pane made the window taller and every spare point went into the header row instead of the list, leaving the toggle vertically centred in a blank band with the board stranded below it. The handle now declares `noIntrinsicMetric` width by fixed height, the strip takes a definite height rather than a `minHeight` floor, and the header is `fixedSize(vertical:)` so a taller window can only ever feed the list, never the chrome.
- Expansion now caps the panel height instead of sliding the whole window up when it will not fit below its top edge. Growth is downward from a fixed top in both window modes; previously `applyFrame` clamped `origin.y` upward, which moved the top. Only reachable when detached low on a display — anchored under the menu bar there is always room.
- Fixed pull requests not appearing next to branches, which was two compounding query mistakes. `Ref.associatedPullRequests` is a *computed* association that lags badly for recent PRs — verified live, where two PRs merged minutes earlier reported `totalCount: 0` on their own branch refs while months-old PRs resolved fine — and the query also filtered to `states: OPEN`, so merged PRs were excluded even when the association did resolve. Branch PRs now come from the repository's own pull request list mapped by `headRefName`, newest-updated first, which is what GitHub's Branches page shows.
- The PR pill now carries state, not just a draft flag: green open, grey draft, purple merged, red closed, each with its own icon (`arrow.triangle.pull` / `arrow.triangle.merge` / `xmark.circle`). Clicking it opens the PR in the browser; hovering shows its title. A closed draft reads as closed and a merged PR is never reported as draft, matching GitHub.
- A branch deleted on the remote now drops off the board even while its workflow runs remain in GitHub's history for days, because rows are built from live refs rather than from run history. Covered by a regression test and confirmed live when a merged PR's branch was auto-deleted.
- Packaging / full-send: bump CFBundle version to `1.12`, ship `SOURCR.dmg` on GitHub release `v1.12`, and reinstall `/Applications/SOURCR.app` with launch-log proof for version/build `1.12`.

## 1.11

- Fixed a multi-monitor jump: with two (or more) displays attached, switching Diff ↔ Actions (or any panel height resize) could move the menu-bar panel onto the other screen.
- Root cause: `StatusPanelController.applyFrame` clamped the panel to `statusItem.button.window.screen ?? NSScreen.main`. Apple’s `NSScreen.main` is the **keyboard-focus** display, not the menu-bar display — after clicking inside the panel, clamp math could use the wrong `visibleFrame` and yank `origin.x` across screens.
- On `show()`, SOURCR now captures a sticky open-session anchor: right-edge X, top Y, and the status-item screen’s `visibleFrame` (from the button window’s screen, else the screen intersecting the icon, else `NSScreen.screens.first` — never `NSScreen.main`).
- Diff ↔ Actions / expand / body-height `syncPanelSize` resizes reuse that captured geometry only; they do not re-resolve the screen from focus.
- Hide clears the anchor so the next open re-reads the live status-item position (menu bar moved, display arrangement changed, etc.).
- Fallback when the status item has no window yet uses `NSScreen.screens.first` (menu-bar screen) rather than `NSScreen.main`.
- No change to read-only git/`gh` behavior, refresh cadence, or Diff/Actions data paths — panel positioning only.
- Packaging / full-send: bump CFBundle version to `1.11`, ship `SOURCR.dmg` on GitHub release `v1.11`, and reinstall `/Applications/SOURCR.app` with launch-log proof for version/build `1.11`.

## 1.10

- Unified `git` and `gh` onto one `ExternalProcess` runner (temp-file stdout/stderr + caller-thread `waitUntilExit` + private watchdog timeout) so Actions no longer keeps the older Pipe/`DispatchQueue.global` drain path that 1.8/1.9 already rejected for git.
- Removed the duplicate `gh` process stack (`ResumeOnce`, `DataBox`, pipe readers, nested timeout `TaskGroup`) — less concurrent machinery, one failure model (`ExternalProcessError` mapped to git/`gh` errors).
- Keeps 1.9 product behavior: in-flight Diff/`gh` refreshes may finish after panel hide; FSEvents Diff probes still pause while hidden; per-repo Diff coalesce and read-only guarantees unchanged.
- Still read-only: shared runner only executes the existing allow-listed `git` subcommands and read-only `gh run list` / `gh run view`.
- Docs/README note the single process runner; regression tests for large `-uall` and concurrent status still cover the shared path via `GitService`.
- Packaging / full-send: bump CFBundle version to `1.10`, ship `SOURCR.dmg` on GitHub release `v1.10`, and reinstall `/Applications/SOURCR.app` with launch-log proof for version/build `1.10`.
- No intentional UI changes in this release — reliability/architecture only on top of 1.9.
- Closes the half-migrated state called out after 1.9: both CLIs now share the same process IO strategy instead of drifting.

## 1.9

- Fixed a 1.8 regression that could show stale Diff counts (e.g. AGENTIC “4 changes” while Cursor/git were clean): under concurrent refresh, `GitService` waited on a `DispatchQueue.global` exit callback from another global-queue thread, so the pool could self-deadlock and every `git` call false-timed-out after 20s — cancelling mid-flight then left the last good snapshot on screen.
- Live evidence from 1.8 logs: stretches of panel-open with **no** Diff snapshot lines, plus repeated `git remote get-url origin timed out after 20s` on repos where the same command finishes in ~10ms from a shell.
- `GitService.run` now captures stdout/stderr via temp files (not Pipes) and waits on the caller thread with a private-queue watchdog for terminate — avoids both the large-output pipe-buffer deadlock and the 1.8 GCD “wait for another pool thread to signal exit” false-timeout.
- Softened panel-hide cancellation: hiding the panel still cancels debounced FSEvents probes (no background Diff spam), but in-flight Diff/`gh` refreshes are allowed to finish and update the cache so a quick glance cannot freeze yesterday’s dirty count until the next lucky poll.
- Repo-remove still cancels that repo’s in-flight Diff refresh; Actions coalesce + `gh` timeouts from 1.8 remain.
- Still read-only: only process-wait / panel-hide scheduling changed around existing read-only git and `gh` probes.
- Added a regression test that runs 24 concurrent `loadSnapshot` calls and asserts they finish well under the timeout (guards the false-timeout / pool-deadlock class).
- Kept the 1.8 large-`-uall` pipe-drain test; both deadlock classes are now covered.
- Packaging / full-send: bump CFBundle version to `1.9`, ship `SOURCR.dmg` on GitHub release `v1.9`, and reinstall `/Applications/SOURCR.app` with launch-log proof for version/build `1.9`.

## 1.8

- Fixed a production deadlock that made SOURCR need repeated quits while watching Actions/CD: `GitService` called `waitUntilExit()` **before** draining stdout/stderr, so a large `git status -uall` (pipe output ≳64KB) blocked git on write and SOURCR on wait forever.
- Live evidence from 1.7 sessions: multiple hung `git status --porcelain=v1 -b -uall` children in `/Users/…/phd` stuck in `wt_shortstatus_other → fprintf → __sflush`, with Actions polling dying once those `waitUntilExit` threads exhausted the pool — quit was the only recovery.
- `GitService.run` now reads stdout/stderr concurrently on utility queues while the process runs, then joins; large untracked trees complete instead of wedging the app.
- Added a 20s git command timeout that `terminate`s (then `SIGKILL`s) a stuck child so a single bad repo cannot pin threads indefinitely.
- Diff refresh is now one in-flight task per repo: a newer FSEvents/poll cancels the prior status for that repo instead of stacking N parallel `git status` processes against the same tree.
- FSEvents-driven Diff refreshes are gated on panel visibility (same rule as the 10s timer), and hiding the panel cancels in-flight Diff debounce/repo refresh work plus Actions `gh` work so a background wedge cannot outlive the UI.
- Removing a Diff repo cancels that repo’s in-flight status immediately (no orphaned children after “Remove from Diff”).
- Hardened Actions the same way: `gh` runs drain pipes while running, and each `gh` call has a 25s timeout so the Actions coalesce latch (`isRefreshingActions`) cannot stick true forever after a hung network/CLI call.
- Still read-only: hardening only changes process IO/lifetime around existing `status`/`diff`/`show`/`rev-parse`/`ls-files`/`remote get-url` and read-only `gh run list` / `gh run view`.
- Added a regression test that builds a temp repo with 2000 untracked files and asserts `loadSnapshot` finishes well under the timeout (guards the pipe-deadlock class of failure).
- Packaging / full-send: bump CFBundle version to `1.8`, ship `SOURCR.dmg` on GitHub release `v1.8`, and reinstall `/Applications/SOURCR.app` with launch-log proof for version/build `1.8`.

## 1.7

- Simplified visible-panel polling: while the menu-bar panel is open and visible, SOURCR now always refreshes **both** Diff and Actions every 10 seconds — not only when a run is in progress or the Actions tab is selected.
- Removed the `shouldPollActions` / `hasRunningActions` gate so a pinned watch (or any open panel) cannot sit on a stale completed/failed/success status for longer than one poll interval, regardless of mode or whether anything looked “running” in the last snapshot.
- The 10s timer still calls the same `refreshVisibleSurfaces` path used on open/foreground, so Diff git status and Actions `gh run list` (+ selected run detail) stay on one cadence and share the existing in-flight coalesce behavior.
- Hidden panel still means no poll traffic: closing the panel stops the network/`gh` work immediately; reopening still does an immediate refresh, then resumes the unconditional 10s loop.
- Docs/README updated to match the simpler rule (“visible → always 10s for Diff + Actions”).
- No change to the read-only guarantee: auto-refresh still only re-runs local git probes and read-only `gh run list` / `gh run view`.
- Manual Refresh buttons remain as a force pull on top of the timer.
- Packaging / full-send: bump CFBundle version to `1.7`, ship `SOURCR.dmg` on GitHub release `v1.7`, and reinstall `/Applications/SOURCR.app` with launch-log proof for version/build `1.7`.

## 1.6

- Auto-refresh on open: every time the menu-bar panel is shown (status-item click or Dock reopen), SOURCR immediately refreshes both Diff (local git) and Actions (`gh run list` / selected run detail) so the first glance is never a stale snapshot from the previous open.
- Foreground refresh: when the app becomes active while the panel is already visible (typical for a pinned watch), Diff + Actions refresh again immediately so focusing the panel also clears staleness without hunting for the Refresh button.
- While the panel stays visible, a single 10-second timer keeps Diff current and also polls Actions whenever any cached run is still in progress **or** the Actions tab is selected — so a long CD cannot sit “running” for minutes after it finished, and browsing Actions is never more than ~10s behind GitHub.
- Polling is gated on panel visibility: when the panel is hidden there is no Actions network traffic; when it is pinned and watching a live run, the 10s cadence alone is enough to flip status/conclusion and stop the live elapsed timer shortly after completion.
- Mode switches no longer cancel an in-flight Actions list refresh, so you can flip to Diff while a pinned CD continues to be polled in the background and still land on an up-to-date Actions list when you return.
- Overlapping Actions refreshes coalesce (a poll tick during an in-flight `gh` does not cancel and restart the request), which keeps the Refresh spinner honest and avoids stampedes when open + timer + focus all fire close together.
- Manual Refresh buttons remain; they force the same paths the timer uses, so muscle memory still works when you want an immediate pull.
- Still read-only: auto-refresh only re-runs `gh run list` / `gh run view` and local `git status`/`diff` — never re-run, cancel, or approve workflows.
- Packaging / full-send: bump CFBundle version to `1.6`, ship `SOURCR.dmg` on GitHub release `v1.6`, and reinstall `/Applications/SOURCR.app` with launch-log proof for version/build `1.6`.

## 1.5

- Added an Actions mode alongside Diff: a Diff / Actions segmented control sits at the top of the right column so you can flip between local SCM changes and GitHub Actions without leaving the menu-bar panel.
- Diff and Actions keep **separate** watched-repo lists (legacy `sourcr.watchedRepos` migrates into Diff only). Mode-specific Settings add/remove repos for the active mode.
- For each Actions repo SOURCR resolves `origin` to a GitHub `owner/repo` (including SSH host aliases like `git@github.com-hb:…`) and lists workflow runs via the read-only `gh` CLI — no Azure remotes, no mutating Actions APIs.
- The Actions list shows only the **latest run per workflow name** (running first). A new in-progress run replaces the prior pass/fail for that workflow, so history does not pile up and status filters are unnecessary.
- Actions loads only on manual Refresh (no polling / no fetch-on-toggle). Clicking a run expands a detail pane to the left using the same anchored-panel gesture as Diff; re-clicking collapses it.
- The left Actions pane shows workflow name, branch, event, live elapsed time (ticking while in progress), a step progress bar, and a condensed step list (current window ± neighbors with ellipsis) so 90-step deploy jobs stay readable.
- Status chrome matches GitHub’s mental model: spinner for in-progress, check for success, x for failure, plus CI/CD/misc badges derived from the workflow name. “Open on GitHub” jumps to the run URL when you need the full log.
- Still strictly read-only: SOURCR never cancels, re-runs, approves, or otherwise mutates workflows. `GitService` only gained a read-only `remote get-url` helper for origin resolution; Actions traffic goes through `gh run list` / `gh run view`.
- Pin toggle (next to Refresh in Diff and Actions) keeps the panel floating above other apps and skips outside-click dismiss; unpin restores normal menu-bar auto-close. Pin state persists in UserDefaults.
- Panel height now fits the open Diff/Actions content (capped at the prior 560pt max): collapsing repos shrinks the window so a pinned single-repo Actions watch doesn’t waste screen space; opening the detail pane still enforces a readable minimum height.
- Repo accordion open/collapse state is remembered per mode (Diff and Actions separately) across mode switches and relaunches.
- Actions elapsed time uses the latest attempt’s `startedAt` (not original `createdAt`), so a re-run after failure shows time since that re-run instead of including the prior attempt and idle gap.
- Actions timing is hardened for missing/`0001-` timestamps, mild clock skew, inverted start/end values, and completed runs where job completion is preferred over a later `updatedAt` bump.
- Packaging / local ship: bump CFBundle version to `1.5`, rebuild `SOURCR.dmg`, and reinstall `/Applications/SOURCR.app` with launch-log proof for version/build `1.5`.

## 1.4

- Fixed nested-folder changes not appearing: files inside an entirely-untracked (new) directory were completely missing from the Changes list, and the directory itself rendered as a single broken “new file” diff with no content.
- Root cause: `GitService.loadSnapshot` ran `git status --porcelain=v1 -unormal`, and `-unormal` collapses a wholly-untracked directory into one `dir/` entry instead of enumerating the files within it. SOURCR then treated that directory path as an untracked “file”, so nested contents never surfaced and the synthetic addition diff had nothing to read.
- Switched the status probe to `-uall`, which lists every untracked file individually — including arbitrarily deep nested paths like `a/b/c/file.txt` — so each real file shows up as its own row with a proper untracked-addition diff.
- Git continues to honor `.gitignore` under `-uall`, so ignored trees (e.g. `node_modules`, `.build`) are not walked; the change only expands directories that are genuinely untracked and would be committed.
- Verified against a freshly created `nest_0/nest_1/…` fixture: all three nested files (`test0.txt`, `nest_0/test1.txt`, `nest_0/nest_1/test2.txt`) now enumerate correctly instead of one directory blob.
- No change to the read-only guarantee: `GitService` still only runs status/diff/show/rev-parse/ls-files and never stages, checks out, or mutates the working tree.
- This is a correctness release on top of the `1.3` icon work; the VS Code-style right-column SCM layout and left-expanding diff behavior are unchanged.
- Packaging / full-send: bump CFBundle version to `1.4`, ship `SOURCR.dmg` on GitHub release `v1.4`, and reinstall `/Applications/SOURCR.app` with launch-log proof for version/build `1.4`.

## 1.3

- Replaced the placeholder AppIcon lettermark (a bold white “S” on a flat blue squircle) with a purpose-drawn SOURCR mark that reads as Source Control instead of a generic initial.
- The new icon is a deep indigo rounded square with a white git branch fork (stem, fork curve, side branch, and hollow commit nodes), plus red/green vertical bars that echo the side-by-side diff pane.
- Tip-node halo accent calls out the current HEAD tip so the glyph still feels “live” at larger Finder sizes without adding text.
- Regenerated the full `AppIcon.icns` size ladder via `make-icon.swift` (16 through 1024) using Core Graphics / `NSBezierPath` so the mark scales cleanly instead of relying on emoji or system fonts.
- Menu-bar status item remains the template `arrow.triangle.branch` SF Symbol (correct for monochrome menu-bar chrome); the AppIcon change is the Finder / Applications / Dock-adjacent identity.
- Kept the product name firmly **SOURCR** in packaging and icon tooling paths (`AppIcon.icns`, `/tmp/SOURCR.iconset`) — no “Sorcerer” branding.
- No runtime SCM behavior changes in this release; this ships icon + `make-icon.swift` + CFBundle bump only on top of the `1.2` stale-diff fix.
- Packaging / full-send: bump CFBundle version to `1.3`, ship `SOURCR.dmg` on GitHub release `v1.3`, and reinstall `/Applications/SOURCR.app` with launch-log proof for version/build `1.3`.

## 1.2

- Fixed a stale open-diff state: if you had a file’s diff expanded on the left and then removed that change in the working tree (so the path no longer appears under Changes / Untracked), SOURCR could keep the left pane open with “Select a changed file to view its diff” and leave the owning repo highlighted as if a diff were still active.
- Root cause: after a successful status refresh, `AppState` only reloaded the open diff when `selectedFile` still resolved against the new snapshot. When the path left the porcelain list, `selectedFile` became `nil`, so neither a reload nor a clear ran — `selectedFileID`, `diffRepoID`, and `isExpanded` stayed set indefinitely.
- Added `reconcileOpenDiff(afterRefreshing:)` so every snapshot update for the repo that owns the open selection either reloads the still-listed file or calls `clearSelection()`, which collapses the left pane and drops the active-repo highlight.
- Manual Refresh (force), debounced `.git` FSEvents refreshes, and the background poll all share that reconcile path, so fixing a change outside SOURCR and waiting for auto-refresh or clicking the refresh arrow both close the empty left panel.
- On a failed refresh for the repo that currently owns the open diff, selection is cleared as well so an error snapshot cannot leave a phantom expanded layout behind.
- Kept the tool strictly read-only: reconciliation only inspects status / listed files and never stages, checks out, or mutates the working tree.
- This is a small reliability release focused on selection lifecycle correctness after working-tree changes disappear; the VS Code-style right-column SCM layout from `1.1` is unchanged.
- Packaging / full-send: bump CFBundle version to `1.2`, ship `SOURCR.dmg` on GitHub release `v1.2`, and reinstall `/Applications/SOURCR.app` with launch-log proof for version/build `1.2`.

## 1.1

- Rebuilt the menu-bar panel around a VS Code / Cursor workspace layout: Source Control lives in a fixed right-hand column, and selecting a changed file expands a diff pane only to the left so the SCM column never slides sideways under the cursor.
- Replaced the floating / disconnectable panel behavior with a status-item–anchored `NSPanel` whose right edge stays pinned to the menu-bar icon. Expanding and collapsing a diff grows and shrinks leftward only; clicking outside the panel or the status item dismisses it.
- Combined staged and unstaged modifications into one flat Changes list under each repo (plus untracked files). Removed the unused commit-message text box, the nested “Changes” section header, the top “SOURCE CONTROL” chrome, the Read-only footer label, and the Close button on the diff header — re-clicking a selected file collapses the diff.
- Moved Refresh, Add Repository, and Settings into the bottom footer next to Quit. Settings now opens only inside the right-hand column (never covering the open diff), so Inline / Side By Side and Wrap / No Wrap can be changed while the live diff updates on the left.
- Viewer defaults are Side By Side + Wrap on every launch. Settings exposes both as accent-colored segmented controls (Inline | Side By Side and No Wrap | Wrap) with clear on-state color feedback; the previous single Wrap toggle pill is gone.
- Fixed side-by-side overlap where long lines from the left column bled into the right: each pane is strictly half-width, text is constrained and clipped, wrap stays inside its column, and no-wrap truncates with an ellipsis instead of overflowing.
- Added drag-to-reorder for watched repositories using the same grip-handle / floating preview / accent insertion-line dynamics as NOTR. Order is persisted through UserDefaults via `moveRepo(from:to:)`.
- Performance and reliability: Git status/diff work runs off the main actor, `.git` watchers are debounced, refreshes pause when the panel is hidden, and the first Add Repository Finder sheet no longer greys out Favorites (temporary `.regular` activation around `NSOpenPanel`).
- Packaging / full-send: bump CFBundle version to `1.1`, keep ad-hoc DMG install evidence gated on launch logs under Application Support, and ship the complete UI + panel-controller change set (including `StatusPanelController`, `SOURCRLayout`, and `VSCodeSCMView`) as the live GitHub `v1.1` release asset.

## 1.0

- Ship the first SOURCR menu-bar Source Control viewer as a personal macOS app modeled on the DICTATR packaging and release pipeline (SPM + MenuBarExtra + ad-hoc DMG install).
- Add multi-repository watching with persistent repo list in UserDefaults, Finder reveal, and remove-from-list actions from the repository sidebar.
- Render a VS Code / Cursor-like SCM file list grouped into Staged Changes, Changes (dirty/unstaged), Untracked Files, and an optional Unchanged sample for the current branch only.
- Keep the tool strictly read-only: GitService allowlists status/diff/show/rev-parse/ls-files and never checks out branches, stages, commits, or pushes.
- Expand the menu-bar popover into a wider panel when a changed file is selected and show the diff on the right with Inline and Side By Side layouts.
- Parse unified diffs into line-oriented models with addition/deletion/context/hunk coloring that follows system light and dark appearance via semantic SwiftUI colors.
- Auto-refresh repository snapshots on a short timer and via FSEvents-style DispatchSource watches on each repo `.git` directory so the panel stays current while open.
- Provide settings for unchanged-file sampling and default diff layout, plus AppDiagnostics file logging under Application Support for install/launch verification evidence.
- Include create-dmg.sh / install-release.sh / release-common.sh with changelog verbosity gates, ad-hoc codesign verification, and launch-log proof that `/Applications/SOURCR.app` started at the expected version/build.
- Add DiffParser unit tests covering unified parsing, side-by-side edit pairing, and synthetic untracked-file additions so basic diff rendering stays covered in CI.
