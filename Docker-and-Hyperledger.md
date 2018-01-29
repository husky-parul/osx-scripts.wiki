docker kill $(docker ps -q)
docker rm $(docker ps -aq)
docker rmi $(docker images dev-* -q)


cd ~/fabric-tools
./downloadFabric.sh
./startFabric.sh
./createComposerProfile.sh


cd ~/fabric-tools
./stopFabric.sh
./teardownFabric.sh


/Users/t95kozl/ui/11-09-17/blockchain-poc/agent-mgmt-network/Users/t95kozl/ui/11-09-17/blockchain-poc/agent-mgmt-network


mkdir dist
composer archive create -a dist/agent-mgmt-network.bna --sourceType dir --sourceName .



composer network deploy -p hlfv1 -a agent-mgmt-network.bna -i admin -s adminpw


composer network ping -n my-network -p hlfv1 -i admin -s adminpw

cd ..

Composer-rest-server -p hlfv1 -n agent-mgmt-network -I admin -s adminpw -N never -w true