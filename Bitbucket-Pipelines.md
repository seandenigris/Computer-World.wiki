#Cloning a Private Repo

From [Bitbucket](https://community.atlassian.com/t5/Bitbucket-questions/Re-How-can-I-use-SSH-in-Bitbucket-Pipelines/qaq-p/347346/comment-id/12204#M12204):
1. Set up an SSH Key
2. Upload it to https://bitbucket.org/account/user/[USERNAME]/ssh-keys/
3. Paste the Base64-encoded private key (via `base64 ./path/to/id.rsa | pbcopy`) into a secured environment variable (at https://bitbucket.org/account/user/[USERNAME]/addon/admin/pipelines/account-variables
4. Add the SSH Key Before Cloning:
```bash
echo $PRIVATE_KEY > ~/.ssh/id_rsa.tmp
base64 -d ~/.ssh/id_rsa.tmp > ~/.ssh/id_rsa
chmod 600 ~/.ssh/id_rsa
```