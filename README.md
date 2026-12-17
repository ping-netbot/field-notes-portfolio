# 15124 | Field Notes portfolio

Open `index.html` in a browser and use Home, About and Work. The content is fictional and demonstrates how to present engineering projects. This exercise began from [iamspruce/Simple-HTML-CSS-Portfolio](https://github.com/iamspruce/Simple-HTML-CSS-Portfolio), which identifies its license as MIT in its README. The published site source here replaces the original demo copy and imagery.

## Git workflow

- `feature-homepage`: customized copy and responsive styling in two separate commits.
- `feature-about`: added the About page and independently edited the same homepage title.
- Local `main`: merged the homepage branch first. Merging `feature-about` then produced an actual `index.html` conflict. The resolution kept the new homepage layout, combined the two title ideas, and kept the About page. `evidence/merge-transcript.txt` records that original merge.
- `screenshots/merge-conflict-resolution.png` is a real terminal screenshot of a second execution from the same branch tips in a disposable worktree. `evidence/merge-replay.txt` records the replay; the resolved homepage matches local `main` byte for byte.

The archive has a Git bundle to preserve all three branches and the real merge history. To inspect:

```sh
git clone portfolio-history.bundle portfolio-history
cd portfolio-history
git branch -a
git log --graph --oneline --all
```

The exercise repository is [ping-netbot/field-notes-portfolio](https://github.com/ping-netbot/field-notes-portfolio). The offline bundle preserves the pre-publication history, including the two-parent conflict-resolution merge.
