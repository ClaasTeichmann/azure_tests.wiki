# Install Tools under Ubuntu-20.04
We used the following tools. We describe how we installed them and where to find instructions.

## Batch Explorer

Instructions can be found here: https://azure.github.io/BatchExplorer/

    wget -nc https://batchexplorer.azureedge.net/stable/2.11.0-stable.541/batch-explorer_2.11.0-stable.541_amd64.deb
    sudo apt install ./batch-explorer_2.11.0-stable.541_amd64.deb

## Storage Explorer

Instructions can be found here: https://snapcraft.io/storage-explorer

    sudo snap install storage-explorer
    snap connect storage-explorer:password-manager-service :password-manager-service

## Azure-CLI

To install the most recent version of the azure-cli, I used this [guide](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-linux?pivots=apt)

    sudo apt-get update
    sudo apt-get install ca-certificates curl apt-transport-https lsb-release gnupg

    curl -sL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/microsoft.gpg > /dev/null

    AZ_REPO=$(lsb_release -cs)
    echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ $AZ_REPO main" | sudo tee /etc/apt/sources.list.d/azure-cli.list

    sudo apt-get update
    sudo apt-get install azure-cli

## AzureCopy (not done)

Install azcopy using this [guide](https://docs.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10):

    cd ~/bin
    tar -xzvf ../Downloads/azcopy_linux_amd64_10.13.0.tar.gz 
    mv azcopy_linux_amd64_10.13.0/* .

