# d


## SSH Authentication

- Must configure a proper username and password along with working VM
- If you want to configure your own keys:

ssh-keygen

ssh-copy-id username@remote_host

cat ~/.ssh/id_rsa.pub | ssh username@remote_host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"

mkdir -p ~/.ssh

echo public_key_string >> ~/.ssh/authorized_keys

ssh username@remote_host

- Process may already be configured and can just ssh username@remote_host alternatively
