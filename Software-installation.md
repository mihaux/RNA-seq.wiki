Following tools need to be downloaded and installed prior to running the pipeline:

- FastQC (version 0.11.8) [source: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/]

```
wget "https://www.bioinformatics.babraham.ac.uk/projects/fastqc/fastqc_v0.11.8.zip"
unzip fastqc_v0.11.8.zip
cd FastQC
chmod 755 fastqc      # execution rights needs to be given
```

- Trimmomatic (version 0.39) [source: http://www.usadellab.org/cms/?page=trimmomatic]

```
wget "http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/Trimmomatic-0.39.zip"
unzip Trimmomatic-0.39.zip
```

- STAR (version 2.7.3a) [source: https://github.com/alexdobin/STAR/]

```
wget https://github.com/alexdobin/STAR/archive/2.7.3a.tar.gz
tar -xzf 2.7.3a.tar.gz
cd STAR-2.7.3a
cd STAR/source        # needs to be compiled
make STAR
```

- samtools (version 1.10) [source: http://www.htslib.org/doc/samtools.html]. 
NOTE: source for downloading the latest release: http://www.htslib.org/download/

```
wget https://github.com/samtools/samtools/releases/download/1.10/samtools-1.10.tar.bz2
tar -xf samtools-1.10.tar.bz2
cd samtools-1.10
./configure --prefix=/where/to/install # /where/to/install to be replaced with either the same directory or with another one where the software will be installed 
make
make install
```
  
- Picard Tools (version 2.22.6) [source: https://broadinstitute.github.io/picard/]

```
git clone https://github.com/broadinstitute/picard.git
cd picard
./gradlew shadowJar
# running picard
java -jar /home/home02/ummz/tools/picard/build/libs/picard.jar -h 
```

- Cufflinks (version 2.2.1) [source: http://cole-trapnell-lab.github.io/cufflinks/assets/downloads/cufflinks-2.2.1.OSX_x86_64.tar.gz]

```
wget http://cole-trapnell-lab.github.io/cufflinks/assets/downloads/cufflinks-2.2.1.Linux_x86_64.tar.gz
tar zxvf cufflinks-2.2.1.tar.gz
```

- Rsubread:featureCounts() (version 2.0.1) [source: https://bioconductor.org/packages/release/bioc/html/Rsubread.html]

```
# to be installed through R or conda
```

- Salmon (version 1.4.0) [source: https://github.com/COMBINE-lab/salmon]  
[Salmon's website](https://combine-lab.github.io/salmon/)    
[Full documentation](https://salmon.readthedocs.io/en/latest/index.html)  

**NOTE:** there's an alternative way of installing Salmon via bioconda, check it [here](https://combine-lab.github.io/salmon/getting_started/)

```
# download the pre-compiled binaries from the releases page
wget https://github.com/COMBINE-lab/salmon/releases/download/v1.4.0/salmon-1.4.0_linux_x86_64.tar.gz

# decompress the binary
tar xzvf salmon-1.4.0_linux_x86_64.tar.gz


```