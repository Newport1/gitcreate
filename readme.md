##simple shell function to turn a folder into a private git repo in two words

gitcreate() {
  if [ -z "$1" ]; then
    echo "Usage: gitcreate <repo-name>"
    return 1
  fi

  git init &&
  git add . &&
  git commit -m "Initial commit" &&
  gh repo create "$1" --private --source=. --remote=origin --push
}
