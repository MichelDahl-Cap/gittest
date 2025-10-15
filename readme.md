ssh-keygen -t ed25519 -C "micheldahl@capgemini.com"

eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

cat ~/.ssh/id_ed25519.pub | clip


https://github.com/settings/keys


ssh -T git@github.com

Hi MichelDahl-Cap! You've successfully authenticated, but GitHub does not provide shell access.

git config --global user.name "Michel Dahl"
git config --global user.email "micheldahl@capgemini.com"

git config --global --list



