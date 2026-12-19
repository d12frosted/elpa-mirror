This package provides a uniform Emacs interface for various
AI-assisted software development CLI tools.  Its purpose is to
offer a consistent user experience across different AI backends,
providing context-aware code actions, and integrating seamlessly
with AI-driven agile development workflows.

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

Key features:
  - Transient-driven Hub (C-c a) for all AI capabilities.
  - One key switching to different AI backend (C-c a s).
  - Context-aware code actions (change code, implement TODOs, explain code, @ completion).
  - Agile development workflows (TDD cycle, refactoring navigator, review helper, Build / Test feedback loop).
  - Seamless prompt management using Org-mode.
  - AI-assisted bash commands and productivity utilities.
  - Multiple AI coding sessions management.

Many features are ported from aider.el, making it a powerful alternative for
developers who wish to switch between modern AI coding CLIs while keeping
the same interface and agile tools.
