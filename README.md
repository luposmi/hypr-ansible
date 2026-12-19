# hypr-ansible
This ansible playbook is meant for post installation configuration of a linux arch system.
If you want to use this playbook, note that it
1. Creates a custom x11 keymap which is a mixture of the de and us keymap
2. Changes the SDDM theme and enables autologin to a hyprland session of user "mainuser"
3. installs (but not removes) a bunch of packages.
4. it was build for my personal use and so has many configuration that may only apply for my needs

# TODOS BEFORE RUN
- add ssh key from client on host
    - user should be different from gui user, e.g., ansible and needs to have sudo priviliges
- install python on client
- disconnect from gui user on client
- add the dotfiles key (see below)

# Dotfiles key
The dotfiles contain secrets encrypted with an age key. The playbook installs that key from
`roles/user/files/chezmoi/key.txt`, which is not in git, so add it once on each computer you run the
playbook from. Without it, the playbook stops at "Copy the chezmoi config and age key".

On a computer that already has the dotfiles, encrypt the key with the same vault password as the other
vault files (run this in the repo folder):

```
ansible-vault encrypt --output roles/user/files/chezmoi/key.txt ~/.config/chezmoi/key.txt
```

Then copy `roles/user/files/chezmoi/key.txt` to the same path in the repo on the other computer, for
example with `scp` or a USB stick. To check it there, this should print `AGE-SECRET-KEY`:

```
ansible-vault view roles/user/files/chezmoi/key.txt | grep -o AGE-SECRET-KEY
```
