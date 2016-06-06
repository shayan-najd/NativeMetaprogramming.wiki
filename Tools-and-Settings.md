I am trying to get started with developing and building GHC. 
I use a variant of the [Docker image](https://github.com/shayan-najd/ghc-docker-dev) (Greg Weber's) suggested on the Haskell wiki to build the code and it works fine for me.
However, I have problems with GHCi and GHC-mod. I have been trying to make them work for a couple of days now. 
I was wondering whether you can share the set of tools and settings (e.g., `.emacs` file) you use here. It will save me a lot of time. 
I will try to add a summary of your answers to Haskell wiki, afterwards. Currently, it does not seem to say anything on how to setup GHCi, or GHC-Mod, to work with the GHC code base.
Also, it would be great to hear about your workflow. What do you do after changing the code? 
Re-compile by `make -jN`?

**Richard:**
 * I use `haskell-mode`, but in a deprecated way, using the "inferior Haskell interpreter". It just allows me to load a file with `C-c C-l`. The newer capabilities of `haskell-mode` allow for various session support options, but I tried and failed (twice!) to make any sense of it. (Note: I'm quite resistant to new tools, as I tend to find time fighting a new tool to be very frustrating and not-at-all fun.) The relevant lines from my `.emacs`:

```
(add-hook 'haskell-mode-hook 'haskell-hook)
(add-hook 'haskell-mode-hook 'inf-haskell-mode)
```

 * Once GHC has built once, just use `make -j<NNN> 2` in the `/ghc` subdirectory. It's quite snappy.

 * On top of that, I have a bunch of stuff just for GHC hacking:

```
;; This variable is the location (relative to where I put projects) for the GHC code I'm working on at the moment.
;; I tend to have many ghcs checked out at once, and this selects among them. I update it with M-: (setq ...)
;; as I work.
(setq ghc-location "ghc") ;; change as necessary

;; This function (bound to M-c below) searches all of GHC for something. I use the command several times a
;; minute while GHC hacking.
(defun rgrep-ghc (regexp)
  (interactive (list (progn (grep-compute-defaults) (grep-read-regexp))))
  (rgrep regexp "*hs" (concat ghc-location-prefix ghc-location "/compiler/")))
  ;; ghc-location-prefix is set to, e.g., "~/hacking/"

  ;; This function (bound to C-q, below) runs `make 2`. Quite convenient. I can also set ghc-compile to
  ;; something else if I want to.
(defun compile-ghc ()
  (interactive)
  (let* ((full-ghc-loc (concat ghc-location-prefix ghc-location))
	 (compile-command (if (boundp 'ghc-compile)
                              (concat "cd " full-ghc-loc "; " ghc-compile)
                              (concat "cd " full-ghc-loc "/ghc; make 2"))))
    (compile compile-command)
    (set-buffer "*compilation*")
    (setq default-directory full-ghc-loc)))

(global-set-key (kbd "M-c") 'rgrep-ghc)

(defun set-compile-ghc ()
  (local-set-key (kbd "C-q") 'compile-ghc))

(add-hook 'haskell-mode-hook 'set-compile-ghc)
```

 * When doing a merge, I always use `smerge-mode`. When I first discovered `smerge-mode`, I had to around to everyone in my office and make them see how wonderful it is. I hate merging (who doesn't?) and have tried a decent number of tools to make this task easier. `smerge-mode` is the first that's actually better than just manually editing diffs.

 * Speaking of merging, you do have this in your `.gitconfig`, don't you:
```
[merge]
	conflictstyle = diff3
```
It makes it so that you can see the original hunk before any editing took place. It's invaluable in understanding how a hunk has diverged.

That's about it for me.
**End Richard**