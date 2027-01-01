AI Code Interface is a lightweight, backend-agnostic Agentic Development
Environment (ADE) for Emacs.  It helps developers work with one or more
coding agents, manage their tasks and sessions, and review and verify
the resulting changes.

Switch agents.  Keep your workflow.  Verify their work.

Emacs editor context, Git worktrees, Magit and Org task files
provide a common development workflow across agents.  Native CLIs keep
their terminal UI, while external Emacs integrations can use their own
interfaces and protocols.  Each agent controls its runtime, tool
permissions and conversation history.

URL: https://github.com/tninja/ai-code-interface.el

Supported AI coding CLIs include:
  - OpenAI Codex
  - Pi
  - Antigravity CLI
  - Opencode
  - Claude Code
  - Muse Code
  - GitHub Copilot CLI
  - Kilo
  - Grok CLI
  - Goose CLI
  - Atlassian Rovo CLI
  - Cursor CLI
  - Kiro CLI
  - Open Interpreter CLI (Codex-compatible)
  - CodeBuddy Code CLI
  - Aider CLI
  - Gemini CLI
  - agent-shell
  - ECA (Editor Code Assistant)

New User Quick Start:
  Install Ghostel (the default terminal backend) before starting a native
  CLI session, or explicitly select another installed terminal backend.
  1) Minimal setup:

     (use-package ai-code
       :config
       (ai-code-set-backend 'codex)
       ;; Optional: use a narrower transient menu on smaller frames.
       ;; (setq ai-code-menu-layout 'two-columns)
       ;; Optional: hide session counts and tab badges.
       ;; (ai-code-session-attention-mode -1)
       (global-set-key (kbd "C-c a") #'ai-code-menu))

  2) First 60 seconds:
     - C-c a a : Start the selected AI CLI session
     - C-c a c : Ask AI to change current function/region
     - C-c a q : Ask question only (no code change)
     - C-c a z : Jump back to active AI session buffer

Basic configuration example:

(use-package ai-code
  :config
  ;; use codex as backend, other options are 'pi, 'gemini, 'github-copilot-cli, 'open-interpreter, 'opencode, 'kilo, 'grok, 'goose, 'rovo, 'claude-code-ide, 'claude-code-el, 'claude-code, 'cursor, 'kiro, 'codebuddy, 'aider, 'agent-shell, 'eca
  (ai-code-set-backend 'codex) ;; set your preferred backend
  ;; Optional: use a narrower transient menu on smaller frames
  ;; (setq ai-code-menu-layout 'two-columns)
  (global-set-key (kbd "C-c a") #'ai-code-menu)
  ;; Optional: Use vterm or eat instead of the default Ghostel terminal.
  ;; (setq ai-code-backends-infra-terminal-backend 'vterm) ;; 'eat is another option
  ;; Optional: Disable @ file completion in comments and AI sessions
  ;; (ai-code-prompt-filepath-completion-mode -1)
  ;; Optional: Configure AI test prompting mode (e.g., ask about running tests/TDD) for a tighter build-test loop
  (setq ai-code-auto-test-type 'ask-me)
  ;; Optional: Disable numbered next steps for discussion prompts at send time
  ;; (setq ai-code-discussion-auto-follow-up-enabled nil)
  ;; Optional: Show candidates as you type in task file, using company
  ;; (add-hook 'ai-code-prompt-mode-hook #'ai-code-prompt-completion-setup)
  ;; Optional: Turn on auto-revert buffer, so that the AI code change automatically appears in the buffer
  (global-auto-revert-mode 1)
  (setq auto-revert-interval 1) ;; set to 1 second for faster update
  )

Key Features:
  - Workspaces and sessions: Git worktrees, Emacs frame/tab actions,
    multiple concurrent sessions across backends, session tabs, a
    dashboard, and mode-line attention indicators.
  - Context engineering: editable prompts, source/region/function and
    Magit hunk context, Dired selections, file/symbol completion, and
    an optional built-in Emacs MCP server for supported agents.
  - Task continuity: Org task files for requirements, decisions, notes
    and evidence, with design, resume, handoff and independent review
    workflows that work across agents.
  - Human-supervised development: context-aware code changes, TDD,
    acceptance tests, refactoring, Magit diff and hunk annotations,
    PR review, and verification against original requirements.
  - One consistent interface: the C-c a transient menu provides agent
    and terminal selection, code actions and project utilities.

Future Direction:
  Make workspaces easier to set up and revisit, improve session
  attention signals, and help developers inspect changes and reuse
  review and verification evidence.  Strengthen Org and MCP continuity
  across agents.  Build on Emacs, Git and Magit, keeping the everyday
  single-agent workflow simple as multi-agent supervision improves.

Many of the context-aware code actions and agile workflows originated
in aider.el.
