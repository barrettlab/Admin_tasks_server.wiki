# Remove Anaconda3 from your home directory and install in a specific place


### uninstall anaconda from home directory
```bash
rm -rf ~/anaconda3
```
### This is because anaconda fills up your home directory quickly! ('~', or /home/cbarrett)
```bash
cd /usr/local/src
sudo mkdir conda_envs
```
### Make the dir excutable
```bash
sudo chmod -R 777 conda_envs
cd conda_envs
```
### Now, re-download Anaconda3, You will set up you conda environment in /usr/local/src/conda_envs 
```bash
curl –O https://repo.anaconda.com/archive/Anaconda3-2020.11-Linux-x86_64.sh
```
### Run the check sum
```bash
sha256sum Anaconda3-2020.11-Linux-x86_64.sh

### output: 2b9f088b2022edb474915d9f69a803d6449d5fdb4c303041f60ac4aefcc208bb  Anaconda3-2020.11-Linux-x86_64.sh
```

### Now, install anaconda:

```bash
sudo bash Anaconda3-2020.11-Linux-x86_64.sh
```
### Press enter to accept license, then 'yes' to continue

## Now, instead of proceeding with installation to your home dir, specify the path you set up for your environment!
### Enter the following. You will specify a new environment called 'conda'
```bash
/usr/local/src/conda_envs/conda
### This should do it!
### Now reset your environment
source ~/.bashrc

### You should be all set now.
```
## Now, let's install some software with conda
```bash
conda install -c bioconda mashmap
### here is the link to mashmap: https://github.com/marbl/MashMap
### Now, type 'mashmap' to see if it installed correctly
mashmap
### Output: 
ERROR, skch::parseandSave, Provide reference file(s)

### Let's try the full command with a reference plastid genome and some pacbio reads, which are zipped:
mashmap -r plastid.fasta -q pacbio_reads.fastq.gz
```
