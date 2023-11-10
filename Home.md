Welcome to the VirusHunterGatherer wiki!
==================
<!--- TOC START -->

Table of Contents
-----------------
- [Downloading blast databases](#downloading-blast-databases)

<!--- TOC END -->

Downloading blast databases
---------------------------
To utilize the functionalities of VirusHunterGatherer tool, it is essential to have the blast databases, including refseq_protein, viral_genomic, and filter, installed on your system. NCBI provides a convenient perl script [`update_blastdb.pl`](https://www.ncbi.nlm.nih.gov/IEB/ToolBox/CPP_DOC/lxr/source/src/app/blast/update_blastdb.pl) to download and update these databases.

**Example:**
* To download the refseq protein database, use the following bash script:
```
# download refseq_protein via NCBI's update script
echo "--- UPDATING refseq_protein ---"
../update_blastdb.pl --decompress refseq_protein > x_download.log 2>&1
../update_blastdb.pl refseq_protein > x_download.log 2>&1

for gzf in *.tar.gz
do
	echo "extracting ${gzf}"
	tar -zxvf ${gzf}
done

rm *.tar.gz
rm *.tar.gz.md5
```

The script will download the selected database and place it in your specified directory. For more details, refer to the [official NCBI documentation](https://www.ncbi.nlm.nih.gov/books/NBK62345/).



