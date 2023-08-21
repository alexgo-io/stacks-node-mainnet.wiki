## How is the backup built

We have a server running an up-to-date stacks node along with the api server, the same setup as described in this repo, except that the data folders are in a btrfs subvolume at `/data/mainnet`.

And we run the following script in cronjob to take a snapshot every day.

```bash
#!/bin/bash
REPO=alexgo-io/stacks-node-mainnet
RELEASE_DIR=~/gh-release
rm -rf $RELEASE_DIR
mkdir $RELEASE_DIR
curl -s http://127.0.0.1:3999/extended/v1/status | jq > $RELEASE_DIR/status.json
curl -s http://127.0.0.1:3999/v2/info | jq > $RELEASE_DIR/info.json
export BLOCK=$(cat $RELEASE_DIR/status.json | jq .chain_tip.block_height)
export API_VERSION=$(cat $RELEASE_DIR/status.json | jq -r .server_version)
export NODE_VERSION=$(cat $RELEASE_DIR/info.json | jq -r .server_version)
echo "Starting backup at block height $BLOCK, $API_VERSION, $NODE_VERSION"

cd /data/mainnet
./stop.sh
btrfs subvolume snapshot /data/mainnet -r /data/snapshot
./start.sh
cd /data/snapshot

bash -c "tar -Oczv postgresql | split -b 2000M -d - $RELEASE_DIR/postgresql.tar.gz." &
bash -c "tar -Oczv stacks-node | split -b 2000M -d - $RELEASE_DIR/stacks-node.tar.gz." &
wait

cd $RELEASE_DIR
btrfs subvolume delete /data/snapshot

echo "Block height: $BLOCK, $NODE_VERSION, $API_VERSION" > NOTES.md
echo >> NOTES.md
echo "To restore from this backup, run the following scripts:" >> NOTES.md

echo >> NOTES.md
echo '```bash
bash -c '"'" >> NOTES.md
ls postgresql.tar.gz.* | sort | while read FILE; do
echo "curl -L https://github.com/$REPO/releases/download/block-$BLOCK/$FILE && \\" >> NOTES.md
done
echo 'true'"'"' | tar -zxv
```' >> NOTES.md

echo >> NOTES.md
echo '```bash
bash -c '"'" >> NOTES.md
ls stacks-node.tar.gz.* | sort | while read FILE; do
echo "curl -L https://github.com/$REPO/releases/download/block-$BLOCK/$FILE && \\" >> NOTES.md
done
echo 'true'"'"' | tar -zxv
```' >> NOTES.md

gh release -R $REPO create block-$BLOCK --draft --notes-file NOTES.md
gh release -R $REPO upload block-$BLOCK *.json
gh release -R $REPO upload block-$BLOCK postgresql.tar.gz.*
gh release -R $REPO upload block-$BLOCK stacks-node.tar.gz.*
gh release -R $REPO edit block-$BLOCK --draft=false --latest

# Clean up archives
TOTAL=$(gh release -R $REPO ls | wc -l)
TO_DEL=$(($TOTAL - 7))
gh release -R $REPO ls | grep 'block-' | grep -v latest | tail -${TO_DEL} | awk '{print $2}' | while read tag; do
  gh release -R $REPO delete -y --cleanup-tag $tag
done
```