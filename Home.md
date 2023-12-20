```
sudo apt install -y fuse-overlayfs

# Needed to support overlayfs.
echo '{
  "storage-driver": "fuse-overlayfs"
}' | sudo tee /etc/docker/daemon.json

```