# SSH Keys

_Note: Windows instructions assume use of GitHub Desktop, which comes with Git Bash tool_

## Check for existing SSH keys

Before you generate an SSH key, you can check to see if you have any existing SSH keys.
1. Open Terminal (Mac/Linux).  Open Git Bash (Windows).
1. Enter `ls -al ~/.ssh` to see if existing SSH keys are present
_Lists the files in your .ssh directory, if they exist_
1. Check the directory listing to see if you already have a public SSH key. By default, the filenames of the public keys are one of the following:

>  _id_rsa.pub_

>  _id_ecdsa.pub_

>  _id_ed25519.pub_

>  _id_dsa.pub_
