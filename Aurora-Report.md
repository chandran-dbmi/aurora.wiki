# 1. Data  
The data transferred can be found in bridges-2 under the folder:

```
/ocean/datasets/aurora/data/aurora
```
Under this folder you can see the following sub-folders.
 
1. DNA-Seq
2. RNA-Seq
3. Methylation
4. HE_slides_101719
5. Metadata
6. XMLs

Softlinks of all the files were used to organize by patient. They can be found in:

```
/ocean/datasets/aurora/data/ByPatient
```


## 1.1. Data Changes

Email from Anthony Bryan (09/09/20): 

> The relabel for AER5 NT1 has been completed at NCH and the updated XML has been uploaded. The new and old barcodes are provided below for your reference. 

|Old_Barcode| New_Barcode |Biospecimen Barcode Bottom|
| -------- | -------- | -------- |
|AUR-AER5-NT1-A-2-1-D-A745-37| AUR-AER5-TTP2-B-2-1-D-A745-37| 175152452|
|AUR-AER5-NT1-A-2-1-R-A742-41| AUR-AER5-TTP2-B-2-1-R-A742-41| 175152357|
|AUR-AER5-NT1-A-2-1-D-A738-43| AUR-AER5-TTP2-B-2-1-D-A738-43 |175156004|

Changes were made in both XML and RedCap (clinical sheet from excel file)
## 1.2. Samples removed

Two samples: AFUG-TTP1 and AER6-TTM4 were removed from PSC and from further analysis because of QC issues. Adrian's [email](https://github.com/chandran-dbmi/aurora/wiki/Aurora-Report#dr-adrian-lees-email-july-2-2020) describing the issue.

# 2. DNA-Seq

## Metadata

Some information about the DNA-Seq data provided by Ben in an email `Friday, September 17, 2021 1:09 PM`:

> 2x150bp sequencing for both WES and WGS.
>  
> If we’re talking ALL samples then average WES is 209X with a 0-583X range and average WGS is 8.5X with a 0-33X range.
>  
> If we go with the sample we decided had passing QC metrics, then average WES is 228X with a 60-583X range and average WGS is 8.8X with a 2.5-33X range.
 
## Sample mislables, deletions etc.

1. Sample AUR-AER5-NT1-A-2-1-D-A738-43 was relabeled to AUR-AER5-TTP2-B-2-1-D-A738-43. This is cause of concern because, the somatic variant files for this entire patient needs to be removed. We need to put in a request to remove the below files:
```
(base) [achakka@bridges2-login012 VCFs]$ pwd
/ocean/datasets/aurora/data/aurora/DNA-Seq/WES/Variants/NonFFPE_Filt/VCFs
(base) [achakka@bridges2-login012 VCFs]$ ls *AER5*
WES_A738_C04_AUR-AER5-NT1.HC.vcf.gz      WES_A738_D04_AUR-AER5-TTM2.MT2.vcf.gz.tbi  WES_A738_F04_AUR-AER5-TTM5.MT2.vcf.gz      WES_A738_G04_AUR-AER5-TTP2.MT2.vcf.gz.tbi
WES_A738_C04_AUR-AER5-NT1.HC.vcf.gz.tbi  WES_A738_E04_AUR-AER5-TTM4.MT2.vcf.gz      WES_A738_F04_AUR-AER5-TTM5.MT2.vcf.gz.tbi  WES_A738_H04_AUR-AER5-TTP3.MT2.vcf.gz
WES_A738_D04_AUR-AER5-TTM2.MT2.vcf.gz    WES_A738_E04_AUR-AER5-TTM4.MT2.vcf.gz.tbi  WES_A738_G04_AUR-AER5-TTP2.MT2.vcf.gz      WES_A738_H04_AUR-AER5-TTP3.MT2.vcf.gz.tbi

(base) [achakka@bridges2-login012 SNPEff_Ann]$ pwd
/ocean/datasets/aurora/data/aurora/DNA-Seq/WES/Variants/NonFFPE_Filt/SNPEff_Ann
(base) [achakka@bridges2-login012 SNPEff_Ann]$ ls *AER5*
WES_A738_C04_AUR-AER5-NT1.HC.ann.vcf.gz      WES_A738_D04_AUR-AER5-TTM2.MT2.ann.vcf.gz.tbi  WES_A738_F04_AUR-AER5-TTM5.MT2.ann.vcf.gz      WES_A738_G04_AUR-AER5-TTP2.MT2.ann.vcf.gz.tbi
WES_A738_C04_AUR-AER5-NT1.HC.ann.vcf.gz.tbi  WES_A738_E04_AUR-AER5-TTM4.MT2.ann.vcf.gz      WES_A738_F04_AUR-AER5-TTM5.MT2.ann.vcf.gz.tbi  WES_A738_H04_AUR-AER5-TTP3.MT2.ann.vcf.gz
WES_A738_D04_AUR-AER5-TTM2.MT2.ann.vcf.gz    WES_A738_E04_AUR-AER5-TTM4.MT2.ann.vcf.gz.tbi  WES_A738_G04_AUR-AER5-TTP2.MT2.ann.vcf.gz      WES_A738_H04_AUR-AER5-TTP3.MT2.ann.vcf.gz.tbi
``` 

We confirmed this from Ben in a zoom call, which was attended by Uma, Rahil and Anish. 
The above mentioned `AER5` VCF files from Raw VCF (NonFFPE) and SNPeff_Ann (NonFFPE) have been deleted by Luke from PSC. He included a README in place of these files.

2. We received 139 FFPE filtered VCF files from Ben again in the first week of Oct, 2021. We noticed he had sent us two extra samples by mistake. These samples (AER6-TTM4-A-1-1-D and AFUG-TTP1-A-1-0-D) were removed (from FFPE freezeset for now) for quality reasons and are not a part of final dbGAP upload.
Since, the normal sample for patient AER5 was removed previously, Ben used AUR-AER5-TTM2-A-1-1-D-A738-43 (A738_D04) as normal. Ben had also sent a somatic VCF for this sample. Since, this sample was used as normal, it was removed from the freeze-set as well. So, in the end we have only 136 VCF files for freeze set. 

So, the following files need to removed from PSC for quality reasons:
```
(base) [achakka@bridges2-login012 VCFs]$ pwd
/ocean/datasets/aurora/data/aurora/DNA-Seq/WES/Variants/FFPE_Filt_FreezeSet/VCFs
(base) [achakka@bridges2-login012 VCFs]$ ls A738_F05*
A738_F05.MT2.filtered.vcf.gz  A738_F05.MT2.filtered.vcf.gz.tbi
(base) [achakka@bridges2-login012 VCFs]$ ls A739_G08*
A739_G08.MT2.filtered.vcf.gz  A739_G08.MT2.filtered.vcf.gz.tbi
```

```
(base) [achakka@bridges2-login012 SNPEff_Ann]$ pwd
/ocean/datasets/aurora/data/aurora/DNA-Seq/WES/Variants/FFPE_Filt_FreezeSet/SNPEff_Ann
(base) [achakka@bridges2-login012 SNPEff_Ann]$ ls A738_F05*
A738_F05.MT2.ann.filtered.vcf.gz  A738_F05.MT2.ann.filtered.vcf.gz.tbi
(base) [achakka@bridges2-login012 SNPEff_Ann]$ ls A739_G08*
A739_G08.MT2.ann.filtered.vcf.gz  A739_G08.MT2.ann.filtered.vcf.gz.tbi

```

The following samples needs to be removed because, this tumor sample is used as normal in patient AER5.
```
(base) [achakka@bridges2-login012 SNPEff_Ann]$ pwd
/ocean/datasets/aurora/data/aurora/DNA-Seq/WES/Variants/FFPE_Filt_FreezeSet/SNPEff_Ann
(base) [achakka@bridges2-login012 SNPEff_Ann]$ ls A738_D04*
A738_D04.MT2.ann.filtered.vcf.gz  A738_D04.MT2.ann.filtered.vcf.gz.tbi
(base) [achakka@bridges2-login012 SNPEff_Ann]$ cd ../VCFs/
(base) [achakka@bridges2-login012 VCFs]$ ls A738_D04*
A738_D04.MT2.filtered.vcf.gz  A738_D04.MT2.filtered.vcf.gz.tbi
```
Update: The above mentioned files have been removed by Luke at PSC from FFPE_Filt_FreezeSet

## Deleting the above AER5 samples from WGS as well

The reason for removal is because AER5 NT1 samples is TTP2 after reanalyzing, AER5 NT1 sample and where it is used as normal control should not be present in AURORA data. 

```
(base) [sethir@bridges2-login013 VCFs]$ pwd
/ocean/datasets/aurora/data/aurora/DNA-Seq/WGS/VCFs
(base) [sethir@bridges2-login013 VCFs]$ ls *AER5*
WGS_A738_C04_AUR-AER5-NT1.HC.vcf.gz        WGS_A738_E04_AUR-AER5-TTM4.MT2.vcf.gz      WGS_A738_G04_AUR-AER5-TTP2.MT2.vcf.gz
WGS_A738_C04_AUR-AER5-NT1.HC.vcf.gz.tbi    WGS_A738_E04_AUR-AER5-TTM4.MT2.vcf.gz.tbi  WGS_A738_G04_AUR-AER5-TTP2.MT2.vcf.gz.tbi
WGS_A738_D04_AUR-AER5-TTM2.MT2.vcf.gz      WGS_A738_F04_AUR-AER5-TTM5.MT2.vcf.gz      WGS_A738_H04_AUR-AER5-TTP3.MT2.vcf.gz
WGS_A738_D04_AUR-AER5-TTM2.MT2.vcf.gz.tbi  WGS_A738_F04_AUR-AER5-TTM5.MT2.vcf.gz.tbi  WGS_A738_H04_AUR-AER5-TTP3.MT2.vcf.gz.tbi

(base) [sethir@bridges2-login013 Annotation]$ pwd
/ocean/datasets/aurora/data/aurora/DNA-Seq/WGS/Annotation
(base) [sethir@bridges2-login013 Annotation]$ ls *AER5*
WGS_A738_C04_AUR-AER5-NT1.HC.ann.vcf.gz        WGS_A738_F04_AUR-AER5-TTM5.MT2.ann.vcf.gz
WGS_A738_C04_AUR-AER5-NT1.HC.ann.vcf.gz.tbi    WGS_A738_F04_AUR-AER5-TTM5.MT2.ann.vcf.gz.tbi
WGS_A738_D04_AUR-AER5-TTM2.MT2.ann.vcf.gz      WGS_A738_G04_AUR-AER5-TTP2.MT2.ann.vcf.gz
WGS_A738_D04_AUR-AER5-TTM2.MT2.ann.vcf.gz.tbi  WGS_A738_G04_AUR-AER5-TTP2.MT2.ann.vcf.gz.tbi
WGS_A738_E04_AUR-AER5-TTM4.MT2.ann.vcf.gz      WGS_A738_H04_AUR-AER5-TTP3.MT2.ann.vcf.gz
WGS_A738_E04_AUR-AER5-TTM4.MT2.ann.vcf.gz.tbi  WGS_A738_H04_AUR-AER5-TTP3.MT2.ann.vcf.gz.tbi
```
## Renaming & Removing BAMs

All BAMs of `AER5 NT1` were renamed to `AER5 TTP2`. These actions of file renaming on Aurora Data at PSC was done by Luke.

```
(base) [sethir@bridges2-login013 BAMs]$ pwd
/ocean/datasets/aurora/data/aurora/DNA-Seq/WES/BAMs
(base) [sethir@bridges2-login013 BAMs]$ ls *.README
WES_A738_C04_AUR-AER5-NT1.Recalibrated.bai.README   WES_A738_F05_AUR-AER6-TTM4.Recalibrated.bam.README
WES_A738_C04_AUR-AER5-NT1.Recalibrated.bam.README   WES_A739_G08_AUR-AFUG-TTP1.Recalibrated.bai.README
WES_A738_F05_AUR-AER6-TTM4.Recalibrated.bai.README  WES_A739_G08_AUR-AFUG-TTP1.Recalibrated.bam.README
(base) [sethir@bridges2-login013 BAMs]$ ls *A738_C04*
WES_A738_C04_AUR-AER5-NT1.Recalibrated.bai.README  WES_A738_C04_AUR-AER5-TTP2.Recalibrated.bai
WES_A738_C04_AUR-AER5-NT1.Recalibrated.bam.README  WES_A738_C04_AUR-AER5-TTP2.Recalibrated.bam

(base) [sethir@bridges2-login012 BAMs]$ pwd
/jet/home/sethir/myocean/Aurora/aurora_data/aurora/DNA-Seq/WGS/BAMs
(base) [sethir@bridges2-login012 BAMs]$ ls *.README
WGS_A738_C04_AUR-AER5-NT1.Recalibrated.bai.README      WGS_A738_F05_AUR-AER6-TTM4.Recalibrated.bam.README
WGS_A738_C04_AUR-AER5-NT1.Recalibrated.bam.bai.README  WGS_A739_G08_AUR-AFUG-TTP1.Recalibrated.bai.README
WGS_A738_C04_AUR-AER5-NT1.Recalibrated.bam.README      WGS_A739_G08_AUR-AFUG-TTP1.Recalibrated.bam.README
WGS_A738_F05_AUR-AER6-TTM4.Recalibrated.bai.README
(base) [sethir@bridges2-login012 BAMs]$ ls *A738_C04*
WGS_A738_C04_AUR-AER5-NT1.Recalibrated.bai.README      WGS_A738_C04_AUR-AER5-TTP2.Recalibrated.bai
WGS_A738_C04_AUR-AER5-NT1.Recalibrated.bam.bai.README  WGS_A738_C04_AUR-AER5-TTP2.Recalibrated.bam
WGS_A738_C04_AUR-AER5-NT1.Recalibrated.bam.README      WGS_A738_C04_AUR-AER5-TTP2.Recalibrated.bam.bai

```

However, `AER6-TTM4` and `AFUG-TTP1` were not removed from BAMs. Ideally, these two samples are supposed to be removed as these were extra files generated and had bad QC --> not part of dbGAP upload. Please see above [Sample mislabels and Deletions](#sample-mislables-deletions-etc). Instead, Luke created a README file for these two samples and left the BAM files in the BAMs directories.

```
(base) [sethir@bridges2-login012 BAMs]$ pwd
/jet/home/sethir/myocean/Aurora/aurora_data/aurora/DNA-Seq/WES/BAMs
(base) [sethir@bridges2-login012 BAMs]$ ls *A738_F05*
WES_A738_F05_AUR-AER6-TTM4.Recalibrated.bai         WES_A738_F05_AUR-AER6-TTM4.Recalibrated.bam
WES_A738_F05_AUR-AER6-TTM4.Recalibrated.bai.README  WES_A738_F05_AUR-AER6-TTM4.Recalibrated.bam.README
(base) [sethir@bridges2-login012 BAMs]$ ls *A739_G08*
WES_A739_G08_AUR-AFUG-TTP1.Recalibrated.bai         WES_A739_G08_AUR-AFUG-TTP1.Recalibrated.bam
WES_A739_G08_AUR-AFUG-TTP1.Recalibrated.bai.README  WES_A739_G08_AUR-AFUG-TTP1.Recalibrated.bam.README

(base) [sethir@bridges2-login012 BAMs]$ pwd
/jet/home/sethir/myocean/Aurora/aurora_data/aurora/DNA-Seq/WGS/BAMs
(base) [sethir@bridges2-login012 BAMs]$ ls *A738_F05*
WGS_A738_F05_AUR-AER6-TTM4.Recalibrated.bai         WGS_A738_F05_AUR-AER6-TTM4.Recalibrated.bam.bai
WGS_A738_F05_AUR-AER6-TTM4.Recalibrated.bai.README  WGS_A738_F05_AUR-AER6-TTM4.Recalibrated.bam.README
WGS_A738_F05_AUR-AER6-TTM4.Recalibrated.bam
(base) [sethir@bridges2-login012 BAMs]$ ls *A739_G08*
WGS_A739_G08_AUR-AFUG-TTP1.Recalibrated.bai         WGS_A739_G08_AUR-AFUG-TTP1.Recalibrated.bam.bai
WGS_A739_G08_AUR-AFUG-TTP1.Recalibrated.bai.README  WGS_A739_G08_AUR-AFUG-TTP1.Recalibrated.bam.README
WGS_A739_G08_AUR-AFUG-TTP1.Recalibrated.bam

```

## 2.1. Location
The DNA-Seq files can be found in:

```
DNA-Seq]$ pwd
/ocean/datasets/aurora/data/aurora/DNA-Seq
DNA-Seq]$ tree -d -L 2
(base) [achakka@bridges2-login012 DNA-Seq]$ tree -d -L 2
.
├── Metadata
├── WES
│   ├── BAMs
│   ├── Clonality_Results
│   └── Variants
└── WGS
    ├── Annotation
    ├── BAMs
    ├── CNVs
    └── VCFs

10 directories
```
## 2.2. Files summary
The DNA-Seq data includes data for WES and WGS samples.

**For WES, we have the following files:**

1. BAMs
2. VCFs
3. Cellularity and Clonality

```
.
├── BAMs
├── Clonality_Results
│   ├── ADCB
│   ├── AE5G
│   ├── AE5H
│   ├── AE6X
│   ├── AE6Y
│   ├── AEPZ
│   ├── AER2
│   ├── AER4
│   ├── AER5
│   ├── AER6
│   ├── AER7
│   ├── AER8
│   ├── AERW
│   ├── AERX
│   ├── AERY
│   ├── AF94
│   ├── AF95
│   ├── AF98
│   ├── AF99
│   ├── AF9A
│   ├── AFE4
│   ├── AFE5
│   ├── AFE6
│   ├── AFE7
│   ├── AFE9
│   ├── AFEA
│   ├── AFEC
│   ├── AFKB
│   ├── AFKD
│   ├── AFKF
│   ├── AFR2
│   ├── AFR3
│   ├── AFR4
│   ├── AFR5
│   ├── AFSL
│   ├── AFSO
│   ├── AFUG
│   ├── AFUI
│   ├── AFUL
│   ├── AFUM
│   ├── AFUN
│   ├── AFUP
│   ├── AG0J
│   ├── AG0M
│   ├── AG0N
│   └── AG12
└── Variants
    ├── 109_vcfs
    ├── FFPE_Filt_FreezeSet
    │   ├── SNPEff_Ann
    │   └── VCFs
    └── NonFFPE_Filt
        ├── SNPEff_Ann
        └── VCFs

56 directories
```

The summary of files can be seen below

| File_type | No. of files | 
| -------- | -------- | 
| BAMs     | 209     | 
| BAIs     | 209     | 
| 109 VCFs     | 109     | 
| NonFFPE_Filt VCFs     | 210     | 
| NonFFPE_Filt SnpEffVCFs     | 211     |
| FFPE_Filt_FreezeSet  VCFs   | 139     | 
| FFPE_Filt_FreezeSet SnpEffVCFs     | 139     | 
| Cellularity & Clonality     | 46     | 

**For WGS, we have the following files:**
1. Fastq
2. BAMs
3. VCFs
4. Annotation VCFs
5. CNVs

| File_type | No. of files | 
| -------- | -------- | 
| BAMs     | 193     | 
| BAIs     | 193     | 
| VCFs     | 193     | 
| Ann VCFs     | 193     | 
| CNV CSV    | 191     | 
| CNV modeled PNGs    | 191     | 
| CNV denoised PNGs    | 191     | 

A table summarizing the number of files can be seen below:

## 2.3. VCF Annotation

WES and WGS VCF files were annotated using Vcf2maf and CRAVAT

### 2.3.1 Vcf2maf
WES and WGS files were filtered to keep only variants which were labeled as PASS. The filtered files were then annotated using Vcf2maf to results MAF files.

The files were combined into one single MAF file and shared.

#### 2.3.1.1. 136 freeze set samples
**Data**

We received new set of variant files from Ben, which had some additional filtering on FFPE samples. Ben had given 139 VCF raw and SNPEff annotation files. Raw files are used for Vcf2maf annotations. 3 samples need to be removed (by PSC Admin) - A738_F05, A739_G08 and A738_D04, so total now is 136) as part of the freeze set. For this new annotation, we had to run on Bridges2 and the following commands were used to get the references.

```
$ module load anaconda
$ condo activate aurora
$ vep_install -a cf -s homo_sapiens -y GRCh38 -c /ocean/projects/bio140004p/shared/References/VEP --CONVERT  
```

**Issues with vcf2maf**

Date: 10-04-2021

There has been issue running current vcf2maf.pl command to convert vcf files to MAF files of newly submitted samples. Following are the issues reported
```
+ vcf2maf.pl --input-vcf /jet/home/sethir/myocean/Aurora/out/DNA-Seq/WES/VCFs/139_FreezeSet_WES/Somatic/A738_A03.MT2.filtered.soma
tic.vcf --output-maf /jet/home/sethir/myocean/Aurora/out/WES/MAFs/139_FreezeSet_WES/A738_A03.MT2.maf --tumor-id A738_A03 --normal-
id A738_H02 --species homo_sapiens --ncbi-build GRCh38 --cache-version 104 --ref-fasta /ocean/projects/bio140004p/shared/Reference
s/Homo_sapiens/Broad/resources-broad-hg38-v0-Homo_sapiens_assembly38.fasta --vep-forks 14 --vep-path /jet/home/sethir/myocean/Auro
ra/tools/ensembl-vep --vep-data /ocean/projects/bio140004p/shared/References/VEP_104
Can't exec "/bin/sh": Argument list too long at /opt/packages/vcf2maf/1.6.21/vcf2maf.pl line 396.
Use of uninitialized value in concatenation (.) or string at /opt/packages/vcf2maf/1.6.21/vcf2maf.pl line 396.
Can't exec "/bin/sh": Argument list too long at /opt/packages/vcf2maf/1.6.21/vcf2maf.pl line 396.
Use of uninitialized value in concatenation (.) or string at /opt/packages/vcf2maf/1.6.21/vcf2maf.pl line 396.
**ERROR: You're either using an outdated samtools, or --ref-fasta is not the same genome build as your --input-vcf. at /opt/packages/vcf2maf/1.6.21/vcf2maf.pl line 410.**

WARNING: Couldn't retrieve bps around chr1:1302884 from reference FASTA: /ocean/projects/bio140004p/shared/References/Homo_sapiens/Broad/resources-broad-hg38-v0-Homo_sapiens_assembly38.fasta
WARNING: Couldn't retrieve bps around chr1:1331220 from reference FASTA: /ocean/projects/bio140004p/shared/References/Homo_sapiens/Broad/resources-broad-hg38-v0-Homo_sapiens_assembly38.fasta
WARNING: Couldn't retrieve bps around chr1:3890617 from reference FASTA: /ocean/projects/bio140004p/shared/References/Homo_sapiens/Broad/resources-broad-hg38-v0-Homo_sapiens_assembly38.fasta
WARNING: Couldn't retrieve bps around chr1:7803573 from reference FASTA: /ocean/projects/bio140004p/shared/References/Homo_sapiens/Broad/resources-broad-hg38-v0-Homo_sapiens_assembly38.fasta
WARNING: Couldn't retrieve bps around chr1:13344987 from reference FASTA: /ocean/projects/bio140004p/shared/References/Homo_sapiens/Broad/resources-broad-hg38-v0-Homo_sapiens_assembly38.fasta
WARNING: Couldn't retrieve bps around chr1:15718338 from reference FASTA: /ocean/projects/bio140004p/shared/References/Homo_sapiens/Broad/resources-broad-hg38-v0-Homo_sapiens_assembly38.fasta
WARNING: Couldn't retrieve bps around chr1:16581899 from reference FASTA: /ocean/projects/bio140004p/shared/References/Homo_sapiens/Broad/resources-broad-hg38-v0-Homo_sapiens_assembly38.fasta
```
This happened when running vcf2maf.pl with VEP of current Ensembl version i.e. 104. Currently rebuilding an older version of v95 which was successful with previous set of somatic vcf files which were generated using mutect2 (MT2). These input vcf files for test are located in
`aurora/data/aurora/DNA-Seq/WES/VCFs` 

We tried re-running the entire set with v95 and we still had warnings. After zoom call with Ben, we decided to ignore the warnings, as even with the warnings, the variants are still being reported in MAF file.

**Mutect2 PASS Issues**

We attempted to use the same filter strategy as we used previously, where we looked for filter column with the label PASS. We tried to confirm this with Ben, to ensure that we were employing the right way of filtering. Ben mentioned that it's probably best to use the entire word "PASS" for filtering. Then, when we looked at the actual VCF file, we noticed that there was an additional filter called as "MT2_PASS", which means, the variants pass the filtering parameters for Mutect2, but they fail the FFPE filters. We were including these variants in our analysis. We changed our filtering parameters to exclude such variants and only look for the word "PASS", which means thes variants pass both the filters set by Mutect2 and FFPE.

### 2.3.2. maftools
The maftools was used to generate oncoplots and co-oncoplots.

The MAF files generated from VCf2maf were all combined together to generate one big MAF file. Since the MAF files had coord_id as their tumor and normal barcodes, we wrote a script to convert them to aliquot ID's.

Then, we read this aliquot barcoded file using maftools and generated plots.

#### 2.3.2.1. Oncoplots
We generated oncoplots for the top50 genes for all samples. We had a separate oncoplot just with most significant genes list as provided to us.

Adrian wanted the sampled ordered by tissue type (metastatic samples first, followed by primary tumor). So, in both the oncoplots, we re-ordered the samples as per request.

Oncoplot HackMD:
https://hackmd.io/DPpgLy7HTYuzqgHPvHfaNw?view

Oncoplot code:
[Oncoplot R code](https://github.com/chandran-dbmi/aurora/blob/master/oncoplots_freezeset.R)

#### 2.3.2.2. Co-oncoplots
We also had a request to see differentially mutated genes with metastatic and primary tumor cohorts. To do this, we split our maf file into two files, with one file containing just the metastatic samples and the other containing only primary tumors. We read both these files separately using maftools package and compare them using `mafCompare` function in the tool. This function gives us a list of most differentially mutated genes between the two cohorts, ordered by their p-value.

Co-oncoplots were generated separately for the top 50 genes and significant genes list.


Paths to oncoplots and Co-oncoplots in Box are

Aurora: Aurora/Oncoplots_134_samples

Aurora DCC: Aurora DCC/Molecular data/Processed data/WGS and WES/PSC_download/WES/Variants/FFPE_Filt_FreezeSet/Oncoplots_134_samples

### 2.3.3 CRAVAT
CRAVAT (https://run.opencravat.org/submit/nocache/index.html) takes input in the VCF format or it's own tab separated format. We used MAF files to obtain input format required for CRAVAT, as VCF files were creating issues.

The CRAVAT results can be found in the folder: WES_144samples_CRAVAT_input.maf/

The CRAVAT produced 4 TSV files:
1. WES_144samples_CRAVAT_input.maf.gene.tsv
2. WES_144samples_CRAVAT_input.maf.mapping.tsv
3. WES_144samples_CRAVAT_input.maf.sample.tsv
4. WES_144samples_CRAVAT_input.maf.variant.tsv

**Filtered Variants and Depth values**   
The variant file (WES_144samples_CRAVAT_input.maf.variant.tsv) is huge (~7GB), so as requested by Dr. Adrian Lee, the variants that were not interesting i.e., do not result in amino acid change were filtered out. The annotations which were filtered out are:
2kb downstream
2kb upstream
3-prime utr
5-prime utr
synonymous
intron
unknown
blanks (any empty cells)

CRAVAT results did not have depth values in them. So, depth values obtained from MAF file were added this filtered variant list as well. It can be found in file: _cravat_variants_filtered_with_depth.tsv_. 7 new columns were added and their description can be found below:
1. t_depth - tumor overall depth
2. t_ref_count - tumor ref allele depth
3. t_alt_count - tumor alt allele depth
4. t_af - tumor allele frequency
5. n_depth - normal overall depth
6. n_ref_count - normal ref allele depth
7. n_alt_count - normal alt allele depth

Notes:
1. If a variant is present in more than one sample, the sample name column lists all the samples which have this variant. They are separated by ‘;’.
2. So, to maintain the same format, each of the 7 depth values were separated by ‘;’ for multi sample variants. 


For e.g., (selected only sample_name and depth columns)
Variants present in only one sample and multiple samples with the depth values look like below:

```
base:samples	t_depth	t_ref_count	t_alt_count	t_af	n_depth	n_ref_count	n_alt_count
A738_H06	8	3	5	0.625	571	571	0
A738_H06;A739_C08	14;62	5;52	9;10	0.642857142857143;0.161290322580645	665;690	665;690	0;0
```

**Significant Genes List**   
A list of 74 significant genes was provided. WES_144samples_CRAVAT_input.maf.variant.tsv was filtered to keep variants found only in these 74 genes. All variants were kept and no other filters were applied. Depth values were added to this file as well. It can be found in: cravat_variants_significant_genes_with_depth.tsv

## 2.4. Notes
1. 7 WES samples were re-analyzed. We received 5 BAMs and 7 annotation VCFs.
2. Clonality and cellularity information were provided with 47 normal patient id's.


## 2.5. Issues
1. 11 patients seem to have tumor name mismatches in the VCF files. This is true for both WES and WGS samples.
2. There are 144 mutect2 variant calling VCF files.
3. 53 VCF files have a mismatch with tumor name and the VCF file.
4. These 53 VCF files belong to 11 patients. The patients are as below:
AUR-AE5H
AUR-AER4
AUR-AER6
AUR-AF99
AUR-AFE4
AUR-AFE5
AUR-AFEA
AUR-AFEC
AUR-AFKB
AUR-AFSO
AUR-AFUL
5. Ben acknowledged the issue and we are yet to receive the corrected VCF files.
6. The CNV files provided includes only the ratios at gene level. We need segmentation files as well.


# 3. RNA-Seq

## 3.1. Location
The RNA-Seq files can be found in the folder:

```
achakka: RNA-Seq$ pwd
/pghbio/aurora/data/aurora/RNA-Seq
achakka: RNA-Seq$ tree -d -L 2
.
└── Aurora
    ├── BAMs
    ├── Fastq
    ├── Level4
    ├── MAFs
    ├── Quants
    └── VCFs
```
Edit (Rahil)
Update: Tree Structure is the same, but path to main directory is different. 
```
RNA-Seq]$ pwd
/ocean/datasets/aurora/data/aurora/RNA-Seq
RNA-Seq]$ tree -d -L 2
.
└── Aurora
    ├── BAMs
    ├── Fastq
    ├── MAFs
    ├── Quants
    ├── SABCS_Level4
    └── VCFs
```

## 3.2. Files summary

The RNA-Seq data includes files for Fastq, BAMs, quants, VCFs and MAfs

A table summarizing the number of files can be seen below:



| File_type | No. of files | 
| -------- | -------- | 
| Fastq R1     | 253     | 
| Fastq R2     | 253     | 
| BAMs     | 253     | 
| BAIs     | 253     | 
| Quant Raw     | 253     | 
| Quant Gene level     | 253     |
| Quant Gene normalized     | 253     |
| Level4 (SABCS)     | 3     | 
| VCFs     | 252     | 
| MAFs     | 2     | 

Update (Rahil) on the table above
| File_type             | No. of files |
|-----------------------|--------------|
| Fastq R1              | 254          |
| Fastq R2              | 254          |
| BAMs                  | 254          |
| BAIs                  | 254          |
| Quant Raw             | 254          |
| Quant Gene level      | 254          |
| Quant Gene normalized | 254          |
| Level4 (SABCS)        | 3            |
| VCFs                  | 255          |
| MAFs                  | 2            |


## 3.3. Notes
1. Initially we received 237 fastqs, BAMs, BAIs and Quants (raw, gene and gene_normalized)
2. Later **16 RNA-Seq samples were resequenced** and their fastqs, BAMs, BAIs and Quants (raw, gene and gene_normalized) were added to the list, bringing the total to 253 samples.
3. Few samples, which were completely absent before were part of the 16 re-sequenced samples. So, it's not strictly re-sequencing as we have few new samples.
4. Level4 files, which include **125 samples from SABCS conference** were provided.
5. We later received VCFs as well, but only for 252 samples. Upon further inspection, we noticed on 251 aliquots overlap.
6. MAF files were also given. The one big file (~65GB), has variants from all VCFs (*assumed*). 
7. A small MAF file which includes only variants from genes brca1, brca2, palb2, atm and chek2 was also provided. *This is assumed to be a subset*.

## 3.4. Issues

### 3.4.1. Re-sequencing issues
1. It was assumed the re-sequenced samples were better than the previous ones. But that's not always the case.
2. Among the 125 SABCS samples, sometimes older samples were picked instead of the new re-sequenced samples.

### 3.4.2. VCF issues
1. We found 251 common aliquots (samples) between my sheet and their mapping file.
2. AUR-AFE4-TTM2-A-1-1-R-A742-41 and AUR-AFE5-TTM10-A-1-1-R-A742-41 is missing in the VCF mapping file.
3. AUR-AE5H-TTM1-A-1-1-R-A742-41 is missing in our list. I double checked the list of files originally provided and can find no record of this sample.
4. Interestingly AUR-AE5H-TTM1 is absent in RNA-Seq, but present in WES/WGS and Methylation.

## 3.5. SABCS
For SABCS conference, the best 125 RNA-Seq aliqout samples were selected. The 16 re-seqeunced samples are not necessarily a part of these 

# 4. Methylation
Four level of files were provided for Methylation data, and they were submitted as V1 and V2.

## 4.1. Location
The files are located in the following directories:

```
achakka: Methylation$ pwd
/pghbio/aurora/data/aurora/Methylation
achakka: Methylation$ tree -d -L 4
.
├── V1
│   └── VARI_MethylationEPIC
│       └── MethylationEPIC__Current
│           ├── MethylationEPIC_Level_1.Batch.Version
│           ├── MethylationEPIC_Level_2.Batch.Version
│           ├── MethylationEPIC_Level_3.Batch.Version
│           └── MethylationEPIC_Level_4.Version
└── V2
    └── VARI_MethylationEPIC
        ├── MethylationEPIC_Archives
        │   └── MethylationEPIC_Level_4.Version
        └── MethylationEPIC__Current
            ├── MethylationEPIC_Level_1.Batch.Version
            ├── MethylationEPIC_Level_2.Batch.Version
            ├── MethylationEPIC_Level_3.Batch.Version
            └── MethylationEPIC_Level_4.Version
```
## 4.2. Files summary

| File_type | No. of files | 
| -------- | -------- | 
| IDAT (level1)     | 396     | 
| TSV (level2)     | 198     | 
| TSV (level3)     | 198     | 
| TSV (level4)    | 1     | 
| TSV (level5)     | 1     | 

## 4.3. Notes
1. V1 files included all levels upto level 5
2. V2 files, which were reanalyzed were also provided. But we have not been provided with level 5 file yet.
3. The following email on Aug 21, 2020:

```
Adrian,
Can you review the file Toshi sent to see if it has the type of annotation we need to create the freeze set.
I've also moved the data to Box under Molecular Data/Freeze Set

Anish,
Please me a note of this file and add it to the documentation.

thanks
uMa
```
## 4.4. Issues
1. The level 4 files provided only the probe id's for V2.
2. We need to know if the annotations will be provided for them, or we need to annotated it by ourselves.



# 5. H&E Slides
## 5.1. Location
H&E slides have files in .svs format. The files can be found in the following location.

```
achakka: HE_slides_101719$ pwd
/pghbio/aurora/data/aurora/HE_slides_101719
achakka: HE_slides_101719$ tree -d
.
├── Metadata
├── nationwidechildrens.org_BRCA.tissue_images.Level_1.517.0.AUR
└── nationwidechildrens.org_BRCA.tissue_images.Level_1.620.0.AUR
```

## 5.2. Files

In total there are 228 H&E .svs images.



# 6. Metadata
Includes pipeline and metadata information.

## 6.1. Location

The metadata files can be found in:

```
achakka: Metadata$ pwd
/pghbio/aurora/data/aurora/Metadata
achakka: Metadata$ tree
.
├── DNA-Seq
│   ├── 180718_Aurora_NCH.xlsx
│   └── Aurora_DNAseq_methods.docx
├── Documentation
├── HandE_slides
│   ├── AUR\ DNA\ A78F\ VA.xlsx
│   ├── AUR\ DNA\ A78G\ IGM.xlsx
│   ├── AUR\ RNA\ A78E\ UNC.xlsx
│   └── slide_to_aur_Id_Link.xlsx
├── Meth
│   ├── Data.description_180921.pdf
│   └── Meth_sample.mapping.tsv
├── Misc
│   ├── Aurora_DATA_2018-09-27_1152.csv
│   ├── Aurora_Patientid_Clinical_Combined_wLabels_10_3_2018.xlsx
│   └── Aurora_specimen_ids.xlsx
└── RNA-Seq
    ├── b1.AURORA_pilot_RNAseq.metadata.final.tsv
    ├── b2_metadata.tsv
    ├── Nextflow
    │   ├── readme_email.txt
    │   └── RNA-Seq_Aurora.zip
    └── RNA.vcf.mapping.file.txt

```
# 7. cBio

### Dated June 7th, 2022

Mike was not able to produce Plots for RNASeq vs CNV on cBIO. This could be accounted for Mutation, RNASeq, and CNV have BCR Aliquot IDs in their input files and cBIO is not able to match IDs across different experiments. In order to resolve this, it was decided to replace BCR Aliquot IDs with BCR Portion ID, which is higher in the hierarchy of IDs for samples, assigned prior to the experiment in which the sample is used. In this way, cBIO will be able to recognize common samples among different experiments. Please see the hierarchy of sample IDs below

<img width="1014" alt="Screen Shot 2022-06-07 at 1 53 38 PM" src="https://user-images.githubusercontent.com/32267950/172450256-a452f354-c591-46a3-8e19-04442153060f.png">


## Mutation
cBio formatted MAF file of 134 freezeset DNASeq Barcode Alquot tumor samples uploaded to Box.
It also contains the latest metadata file for cBio
Path: Aurora/cBio/Files_for_cBio/Mutation
Older files related to cBio mutation is in the *Archive* directory placed in the above mentioned path

*June 7th, 2022*
cBIO modification codes for replacing BCR Aliquot with Portion IDs codes

```
head -n1 ../134_freezeset_cbio_minimal_entrezv3.maf > 134_freezeset_cbio_minimal_entrezv4.maf

tail -n+2 ../134_freezeset_cbio_minimal_entrezv3.maf | perl -ne 'use strict; use warnings; chomp $_; my @line = split(/\t/, $_); my ($port_id) = ($line[2] =~ /(.*?)-D-/); my $line = join("\t", (@line[0..1],$port_id,@line[3..$#line])); print "$line\n";' >> 134_freezeset_cbio_minimal_entrezv4.maf

sed 's/134_freezeset_cbio_minimal_entrezv3.maf/134_freezeset_cbio_minimal_entrezv4.maf/' ../meta_mutation_file.txt > meta_mutation_filev4.txt

```
*Generate Case list*
```
cut -f 3 134_freezeset_cbio_minimal_entrezv4.maf | tail -n+2 | sort -u > sample_list.txt
cat sample_list.txt | datamash transpose > case_list_mut.txt
```

### Dated July, 2022

cBIO changed the format of MAF file as per their documentation. However, it was later realized, it still accepted the old format, but with warnings. 

The new format details in cBIO documentation:
https://docs.cbioportal.org/file-formats/#extended-maf-format

To create the new format, following codes were run
```
# Raw Extended MAF

cut -f 1-30,35,40,39,43,42,131,132 134_freezeset_TumorBarcodeRenamed.maf > /Users/ras143/Documents/Aurora/cBio/Files_for_cBio/DNASeq/07272025_cbio_format/134_freezeset_raw_cbio_extended.maf

# Adjust Sample Barcodes from Aliquot to Portion Barcodes

cut -f 36,37 134_freezeset_raw_cbio_extended.maf | head -n1 > sample_barcodes.txt

cut -f 36,37 134_freezeset_raw_cbio_extended.maf | tail -n+2 | perl -ne 'use strict; use warnings; chomp $_; my @line = split(/\t/, $_); my ($tum_sm, $norm_sm); if($line[0] =~ /-D-/){($tum_sm) = ($line[0] =~ /(.*?)-D-/);} else{$tum_sm = $line[0];} if($line[1] =~ /-D-/){($norm_sm) = ($line[1] =~ /(.*?)-D-/);} else{$norm_sm = $line[1];} print "$tum_sm\t$norm_sm\n";' >> sample_barcodes.txt

# Column positioning for cbio input

cut 1-15 134_freezeset_raw_cbio_extended.maf > maf_info_1-15_cbio.txt

cut -f 16-31 134_freezeset_raw_cbio_extended.maf > maf_info_18-33_cbio.txt

cut -f 32 134_freezeset_raw_cbio_extended.maf > t_ref_count.txt

cut -f 33 134_freezeset_raw_cbio_extended.maf > t_alt_count.txt

cut -f 34 134_freezeset_raw_cbio_extended.maf > n_ref_count.txt

cut -f 35 134_freezeset_raw_cbio_extended.maf > n_alt_count.txt

paste maf_info_1-15_cbio.txt sample_barcodes.txt maf_info_18-33_cbio.txt t_alt_count.txt t_ref_count.txt n_alt_count.txt n_ref_count.txt > 134_freezeset_cbio_extendedv6.maf

# Add NA to empty fields

perl -ne 'use strict; use warnings; chomp $_; my @line = split(/\t/, $_); for(my $i = 0; $i <= $#line; $i++){if(!($line[$i] =~ /\S+/)){$line[$i] = "NA";}} my $line = join("\t", @line); print "$line\n";' 134_freezeset_cbio_extendedv6.maf > 134_freezeset_cbio_extendedv7.maf 


# Chromosome replacement

curl 'https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/405/GCF_000001405.40_GRCh38.p14/GCF_000001405.40_GRCh38.p14_assembly_report.txt' --output GCF_000001405.40_GRCh38.p14_assembly_report.txt

sed 's/^M//g' GCF_000001405.40_GRCh38.p14_assembly_report.txt > GCF_000001405.40_GRCh38.p14_assembly_reportv2.txt

echo -ne "Ensembl_chr\tUCSC_chr\n" > ensembl_ucsc_chrnames_hg38.txt
sed -n '/^# Sequence-Name/, $p' GCF_000001405.40_GRCh38.p14_assembly_report.txt | cut -f 1,10 | tail -n+2 >> ensembl_ucsc_chrnames_hg38.txt

perl column_replace.pl 134_freezeset_cbio_extendedv7.maf ensembl_ucsc_chrnames_hg38.txt 134_freezeset_cbio_extendedv8.maf 5 2

# Add Entrez Gene ID

Rscript add_entrez_dnaseqv2.R
```

The new format only adds more annotation info for the mutation profile of each gene in cBIO portal. The plots remained unaffected b/w old and new format files. For new cBio format a new cBIO portal was created named "FOR TESTING PURPOSES ONLY"

<img width="1114" alt="Screen Shot 2022-08-22 at 2 31 40 PM" src="https://user-images.githubusercontent.com/32267950/185997114-c64c6d90-b9b0-4901-a6ea-5cdb519f2cbd.png">

## CNV
cBio formatted log2CNA file (originally generated Anish; placed in Archive directory) uploaded to Box.
Following changes were made from the Anish's latest log2CNA file, which he last uploaded to Box on June 30, 2021.
1. AER5-TTM2 sample changed to AER5-NT2
2. All Normal samples removed, including AER5-NT2

The new version of log2CNA file with above mentioned changes is *log2CNAv3.txt*

### 137 Freezeset for WGS
As per Susana's latest spreadsheet `Supplementary_Table_2_05-16-2022.xlsx`, which excludes `AUR-AER5-TTP2-B-2-1` as one of the freezeset samples, and being debated among Susana, Katie, and Ben whether to include it or not. As per Uma's instructions, I went ahead and removed its entry from the log2CNA file to be uploaded to cBIO so as to match with Susana's 137 freezeset.

Removing columns for the following samples in log2CNA to reduce it from 142 tumor samples to 137 freezeset
AUR-AER5-TTP2-B-2-1
AUR-AFUL-TTM1-A-1-1 
AUR-AFUL-TTP1-A-1-1 
AUR-AFUO-TTM1-A-1-0  
AUR-AFUO-TTP1-A-1-0 

Steps followed to remove above sample enteries:
 
Find the column numbers for these samples in log2CNA
```
head -n1 ../data_log2CNAv4.txt | perl -ne 'use strict; use warnings; chomp $_; my @line = split(/\t/, $_); my $col; for(my $i = 0; $i <= $#line; $i++){$col = $i + 1; if($line[$i] eq "AUR-AFUL-TTM1-A-1-1"){print "AUR-AFUL-TTM1-A-1-1\t$col\n";} elsif($line[$i] eq "AUR-AFUL-TTP1-A-1-1"){print "AUR-AFUL-TTP1-A-1-1\t$col\n";}elsif($line[$i] eq "AUR-AFUO-TTM1-A-1-0"){print "AUR-AFUO-TTM1-A-1-0\t$col\n";}elsif($line[$i] eq "AUR-AFUO-TTP1-A-1-0"){print "AUR-AFUO-TTP1-A-1-0\t$col\n";}elsif($line[$i] eq "AUR-AER5-TTP2-B-2-1"){print "AUR-AER5-TTP2-B-2-1\t$col\n";}}'
AUR-AER5-TTP2-B-2-1	23
AUR-AFUL-TTP1-A-1-1	82
AUR-AFUO-TTM1-A-1-0	83
AUR-AFUO-TTP1-A-1-0	91
AUR-AFUL-TTM1-A-1-1	141
```
Removing them from current log2CNA
```
cut -f 1-22,24-81,84-90,92-140,142- ../data_log2CNAv4.txt > data_log2CNAv5.txt
sed 's/data_log2CNAv4.txt/data_log2CNAv5.txt/' ../meta_CNA_log2v4.txt > meta_CNA_log2v5.txt
```
Removing them from seg file
```
head -n1 ../seg_file/brca_aurora_cr_igv_hg38_modv4_noM.seg > seg_file/brca_aurora_cr_igv_hg38_modv5_noM.seg

while read line; do port_id=$(echo "$line" | cut -f 1); if [ $(grep -x $port_id removed_samples_bcr_portion.txt | wc -l) -eq 0 ]; then echo "$line" >> seg_file/brca_aurora_cr_igv_hg38_modv5_noM.seg; fi; done < <(tail -n+2 ../seg_file/brca_aurora_cr_igv_hg38_modv4_noM.seg)
```
Generate case list
```
head -n1 data_log2CNAv5.txt | cut -f 3- | datamash transpose > sample_list.txt
cat sample_list.txt | datamash transpose > case_list_cnv.txt
```

### CNV SEG files

After uploading the CNV SEG files there were scaling issues with seg_mean values, because of which 99% of the regions were displaying CNV in the cBIO. This resulted in Ben's group rerunning the CNV analysis with the new pipeline CNVLOH to fix the issue with segments. 

The new segment files shared by Ben's team member (Manali) were of 2 types: cr.igv.seg, and af.igv.seg. Based on looking at the segment file submitted last time, it came from cr.igv.seg, with application of some filters, which I (Rahil) am not aware of. For example, one of the freezeset samples for WGS A738_A02 has the following values:

cBIO file for A738_A02 begin with

```
ID      chrom   loc.start       loc.end num.mark        seg.mean
AUR-AE5H-TTP1-A-1-1     1       92150001        119209000       26622   1.017821
AUR-AE5H-TTP1-A-1-1     1       121734001       124805000       832     1.043039
AUR-AE5H-TTP1-A-1-1     1       11002001        92150000        80331   0.89148
AUR-AE5H-TTP1-A-1-1     7       102691001       118493000       15733   1.142438
```

Whereas, the previous  cr.igv.seg file begins with 

​```
Sample  Chromosome      Start   End     Num_Probes      Segment_Mean
A738_A02        chr1    10001   11000000        10132   0.904594
A738_A02        chr1    11000001        11002000        2       0.000000
A738_A02        chr1    11002001        92150000        80331   0.891480
A738_A02        chr1    92150001        119209000       26622   1.017821
A738_A02        chr1    119209001       121604000       1440    1.140843
A738_A02        chr1    121734001       124805000       832     1.043039
A738_A02        chr1    124820001       124821000       1       0.021989
​```​
Since, I don't know what filters were used, I have shared all of the segments from the new cr.igv.seg files for all freezeset samples with the cBIO people (Ramya) to upload in Aurora Project.

Here are the codes that were run to generate the cBIO formatted file
```
# Concatenate all cr.igv.seg files
head -n1 data_cna_hg38_allsm.seg > data_cna_hg38_allsm_cr.seg
for file in *.cr.igv.seg; do tail -n+2 $file >> data_cna_hg38_allsm_cr.seg; done

# Replace Coord ids with BCR Portion IDs (as was in the previous cBIO file)
perl column_match_merge8.pl data_cna_hg38_allsm_cr.seg coord_id_bcr_portion_list.txt data_cna_hg38_allsm_cr_with_port_id.seg 1 1
cut -f 7 data_cna_hg38_allsm_cr_with_port_id.seg > val1.txt
cut -f 2-6 data_cna_hg38_allsm_cr_with_port_id.seg > val2.txt
paste val1.txt val2.txt > data_cna_hg38_allsm_cr_port_id_only.txt

# Filter for only WGS freezeset samples
head -n1 data_cna_hg38_allsm_cr_port_id_only.txt > data_cna_hg38.seg
grep -F -f freezeset_cbio_cnv_sm.txt data_cna_hg38_allsm_cr_port_id_only.txt >> data_cna_hg38.seg
```


## RNASeq

RNASeq expression file placed by Anish for cBio upload i.e. `AUR_123_col_norm_batch_corrected_limma_using_RAP101_ps_adjsnormal_znormal.txt` is modified to replace BCR Aliquot ID with BCR Portion ID with following commands
```
head -n1 ../AUR_123_col_norm_batch_corrected_limma_using_RAP101_ps_adjsnormal_znormal.txt | perl -ne 'use strict; use warnings; chomp $_; my @line = split(/\t/, $_); my @port_ids; for(my $i = 2; $i <= $#line; $i++){($port_ids[$i - 2]) = ($line[$i] =~ /(.*?)-R-/);} my $samples = join("\t", @port_ids); print "$line[0]\t$line[1]\t$samples\n";' > AUR_123_col_norm_batch_corrected_limma_using_RAP101_ps_adjsnormal_znormalv2.txt

tail -n+2 ../AUR_123_col_norm_batch_corrected_limma_using_RAP101_ps_adjsnormal_znormal.txt >> AUR_123_col_norm_batch_corrected_limma_using_RAP101_ps_adjsnormal_znormalv2.txt

sed 's/AUR_123_col_norm_batch_corrected_limma_using_RAP101_ps_adjsnormal_znormal.txt/AUR_123_col_norm_batch_corrected_limma_using_RAP101_ps_adjsnormal_znormalv2.txt/' ../meta_expression_file.txt > meta_expression_filev2.txt
```
generate case list
```
head -n1 AUR_123_col_norm_batch_corrected_limma_using_RAP101_ps_adjsnormal_znormalv2.txt | cut -f 3- | datamash transpose > sample_list.txt
cat sample_list.txt | datamash transpose > case_list_mrna.txt 
```

## 7.1. Issues (Resolved)!
1. We need discrete CN values. We have only been provided with log2 rations. --> cBIO accepts log2 ratios. No need to convert them to discrete values (Rahil Sethi)
2. MAF files are needed for variant calling. We have them in VCF format. --> VCF files were converted to MAF.


# 8. ESTIMATE

To calculate tumor purity, ESIMATE algorithm was run on gene expression data.

## 8.1. Input
The required input files for this is just gene expression data set, with HUGO symbols.

I used two datasets for calculating tumor purity, which gives us two results. The datasets are:

1. SABCS 125 samples expression dataset provided in Box: `AURORA_UQN_125_log2_w0_70p_batch_corrected_mdctr.st.txt`
2. Gene level count data from 253 samples available in PSC. `/pghbio/aurora/data/aurora/RNA-Seq/Aurora/Quants/gene` 

### 8.1.1. SABCS
The file with log2 values provided in Box was directly used for analysis and the results were generated.

It wasn't clear if log2 values or unlog should be used. So, I unlogged the data as well and ran the algorithm. Both produced the same results.
```
library(estimate)

## SAPS samples
# log values
filterCommonGenes(input.f="../../Results/RNA-Seq/AURORA_UQN_125_log2_w0_70p_batch_corrected_mdctr.st.txt", 
                  output.f="../../Results/RNA-Seq/ESTIMATE/SAPS/genes_log.gct", 
                  id="GeneSymbol")
estimateScore("../../Results/RNA-Seq/ESTIMATE/SAPS/genes_log.gct", 
              "../../Results/RNA-Seq/ESTIMATE/SAPS/estimate_score_log.gct", 
              platform="illumina")
```

### 8.1.2. 253 samples
The gene level counts from 253 samples were used for this analysis. The first two rows includes the sample name and header. So, this had to be removed before proceeding with the analysis.

The raw gene level counts were normalized and converted to CPM values using edgeR package. This CPM matrix was provided as input for ESTIMATE algorithm.
```
library("edgeR")
library(estimate)

# mapping between aliquots and file names (gene-level quants)
map.file <- read.delim2("rnaseq_mapping.txt")
files <- list.files("../../Results/RNA-Seq/Quants/gene", pattern="*salmon_gene.txt", full.names=TRUE)

# list of gene level quant files
metadata <- as.data.frame(files)
metadata$filenames <- gsub("../../Results/RNA-Seq/Quants/gene/", "", files)

# merge mapping file with filenames
metadata <- merge.data.frame(metadata, map.file, by.x = "filenames", by.y = "Gene")

## get count data as dge object
counts = readDGE(files)$counts
colnames(counts) = metadata$BCR.aliquot.barcode

# normalize
d = DGEList(counts=counts)
# Estimate normalization factors using
d = calcNormFactors(d, method="TMM")

# simple design
d = estimateCommonDisp(d)
d = estimateTagwiseDisp(d)
n_cpms = cpm(d, normalized.lib.sizes = TRUE)

# add gene names as a column
gene_names_n <- row.names(n_cpms)
n_cpms <- cbind(gene_names_n, n_cpms)

# write the cpm output
write.table(n_cpms, file = "../../Results/RNA-Seq/Counts/Aurora_253_samples_gene_counts_cpm_TMMnormalized.txt",
            quote = FALSE, sep = "\t", row.names = FALSE)

## ESTIMATE tumor purity
filterCommonGenes(input.f="../../Results/RNA-Seq/Counts/Aurora_253_samples_gene_counts_cpm_TMMnormalized.txt", 
                  output.f="../../Results/RNA-Seq/ESTIMATE/253_samples/genes_ncpms.gct", 
                  id="GeneSymbol")
estimateScore("../../Results/RNA-Seq/ESTIMATE/253_samples/genes_ncpms.gct", 
              "../../Results/RNA-Seq/ESTIMATE/253_samples/estimate_score_ncpms.gct", 
              platform="illumina")
```
## 8.2. Results

The results of both datasets can be found in the excel sheet *estimateresults.xlsx* file on Box.

The stromal, immune and tumor scores of the SABCS (125) samples in the SABCS dataset and does not overlap with SABCS 125 samples in the all 253 samples dataset.

## 8.3. Notes
1. Using log2 or unlog values does not seem to make a difference in the scores.
2. The scores for 125 SABCS samples are different between the datasets.
3. As a sanity check, mapping of file names with aliquot barcodes was rechecked based on the columns names provided by the SABCS dataset. The file mappings were right, and the difference in values is not because of incorrect file mappings.

# 9. Freeze-set

A separate sheet called Files_summary_byBarcodes_08_26_21.xlsx (latest) was created to include samples which were included as part of the analysis. This includes samples for all:
1. DNA-Seq
2. RNA-Seq
3. Methylation

## 9.1. DNA-Seq Freeze-set
This was provided by Ben and later modified to include pilot samples. 11 pilot samples were analyzed by Ben, which was not part of the original freeze-set. This change happened close 08-18-21.

Ben requested to label the freeze-set samples as WES-Yes. One sample is labeled as WESVCF-Yes, as when it was reanalyzed, only VCF file was provided to us. We are not sure if it was reanalyzed at the BAM level or only at the VCF level.

## 9.2. RNA-Seq Freeze-set

Initially the SABCS dataset was used as freeze set (column K in Detailed sheet). Later we used column L in Detailed sheet for RNA-Seq freeze set, as requested by group (Susana I think). Interestingly both sets had 123 samples.

Susana,later added 6 additional samples to the Detailed column L. We added them to freeze set and in total we had 129 freeze set samples.

In summary:
1. RSeq_SABCS used column K from Detailed sheet as freeze set
2. Later, we added RSeq_FreezeSet_123, which included samples from column L from Detailed.
3. Susana, added 6 more samples making the total count to 129 samples (RSeq_FreezeSet_129)

## 9.3. Methylation Freeze-set
Initially we had 150 samples, but later 2 more samples were added making the count to 152.

## 9.4. Notes
It should be noted that AFUG-TTP1 and AER6-TTM4 samples were removed from Freeze-set as per Adrian's [email](https://github.com/chandran-dbmi/aurora/wiki/Aurora-Report#dr-adrian-lees-email-july-2-2020)

The above sample count reflects this change.

# 10. Sample Mislabeling

## Dr. Adrian Lee's email (Jun 23, 2020)

### AFUG TTP1 and AER6 TTM4

Raw and processed sequencing files (e.g. the whole sample folder from that patient) will be archived at PSC and made not available. 

**For processed data at Box:**
1. Susana to remove samples from RNAseq count matrix
2. Toshi to remove samples from Level 4 and 5 data frames
3. Ben we will delete the clonality and CNV files for these cases as these remain as individual files.

### AER5 NT1 and AER5 TTM2 (TTP3 as well?)

One suggestion is to create dummy names e.g AER5 TTPX (AER5 NT1) and AER5 NTX (AER5 TTM1) and then virtually link files to these dummy names. [Note AER5 NT1 is actually a primary taken at autopsy].

Alternative is to rename at the source e.g. bioXML, REDCAP and all files downstream. We will discuss what this would look like and report back next Tues.

### AEF9 TTM1, 2, and 4

Needs some more discussion

## Dr. Adrian Lee's email (July 2, 2020)
Dear All,  
A summary of what I heard on Tues and how we intend to implement this (perhaps with final approval after next Tues meeting).  
AFUG TTP1 and AER6 TTM4 – will proceed with archiving of raw files at PSC out of view, and removal of downstream analysis files.  
### AER5 NT1 and AER5 TTM2
**AER5 TTM2** - as it was harvested as a tumor goal is to leave it as TTM2, but clearly has low purity – will leave labeling as is and note that it was used as a normal for DNA analysis.  
**AER5 NT1** – clearly has primary breast tumor in it. Will rename to either AER5 NT1_TTPX or AER5 TTPX. I don’t think it really matters how this is handled, perhaps former is clearer (AER5 NT1_TTPX). BTW not sure if the X could throw a spanner in any analysis/file searching etc and whether it should just be the next number e.g. TTP4.

Given that we will rename AER5 NT1 some comments and questions for each site:
REDCAP – Katie you will add notes on the switch in Redcap. Are there any data fields in this sample that need changing. As we use this to harvest clinical data and link to XML and downstream data files we need to know what you think will change in Redcap, if anything, and if it changes a pull of the new data will be important.
XML - We think it best if NCH alters the XML for this sample and then send us the new file – if we alter the XML it will be conflicting with the one at NCH.

Once we have the edited XML we will use this to link to the clinical data and all downstream files. We can then do a ‘find and replace’ on file names.  
I enclosed the slides we showed on Tues on how this will happen on the backend.  

All the best  
Adrian
###### tags: `Aurora`

# 11. dbGaP Upload

Susana Provided an Excel workbook called **Supplementary_Table_2** with 1st sheet (AURORA study) will be used as reference to collect tumor samples for 134 DNASeq WES (Mutation Study), 123 RNASeq Study, 133 DNA Methylation Study. For DNASeq WGS which was used for CNV need to be clarified by Uma. In the spreadsheet, Susana labelled the treatment samples to be considered for upload as **TRUE**. Other samples either contain **FALSE** or **DUPLICATE** values and need to be ignored for dbGAP upload. Rahil identified a mistake in Susana's 1st version of **Supplementary_Table_2** in DNASeq WES that sample with portion barcode `AUR-AFEC-TTP1-A-1-0` was identified as DUPLICATE while `AUR-AFEC-TTP2-A-1-1` was identified as TRUE. This was inconsistent with Figure1b workbook that Susana previously sent to be used for considering 134 samples in MAF file to generate Oncoplot and for cBIO upload, where `AUR-AFEC-TTP1-A-1-0` was considered and `AUR-AFEC-TTP2-A-1-1` removed. Susana then identifed the mistake and sent the latest Supplementary Table 2 workbook with the above mentioned correction.
Her latest email:
```
Hi!
 
My previous email was right and Figure 1b and Figure 1e are correct but there is a mistake in supplementary table 2.
 
Both specimens come from the same tumor but AUR-AFEC-TTP2-A-1-1 (Second aliquot) it is the post-treatment sample collected 59 days later than AUR-AFEC-TTP1-A-1-1 specimen. So, AUR-AFEC-TTP2-A-1-1 should be the DUPLICATED sample in the DNAseq and DNAmethylation column. I fixed this in the supplementary table 2, PFA. 
I will let know Chuck and I will change this at some point of the submission process.
 
Thank you both for let me know and double checking on this!! Please let me know if you find any other discrepancies.
 
Best,
 
Susana
``` 
Susana's latest Supplementary Table 2 is uploaded to Box (Aurora/dbGaP) as **Supplementary_Table_2_01-11-22.xslx**

## 11.1 DNASeq WES

Tumor Samples: Susana's Supplementary Table 2 with Samples containing value in **AURORA study** sheet is considered. Spreadsheet with link to Tumor Samples in PSC aurora_data mentioned. 

Normal Samples: Since tumor samples considered for dbGaP upload is in consistent with 134 sample MAF file used for Oncoplots and cBIO upload, the same MAF file lists **Matched Normals** sample names (coord ids) that were used for tumor samples. There were a total of 49 matched normals and spreadsheet containing links to files for **Matched Normals** in PSC aurora_data is also generated.

Files collected for these samples: BAMs, VCFs. For MAFs we're still waiting for Katie to respond if combined MAF used for Oncoplots and cBIO will suffice or MAF for individual 134 samples need to be uploaded? Uma will ultimately let Rahil know about this.

03/29/2022 Update:
After the discussion in the last AURORA meeting on Thursday in Feb 2022, Adrian Lee suggested we only upload raw files in dbGaP. Plus Uma wanted the spreadsheet for dbGaP upload to contain all BCR ids, therefore following changes were made to DNASeq WES dbGaP upload since the last uploaded file:

1. Freezeset and Matched Normals files: 
Regarding samples with 2 BAM files with <tab> word separation, as per Ben Kelly, now contains only the latest bam file name (bam and bai)

2. Matched Normals file only had Coord ID previously. Now it contains Patient and BCR Barcodes as well.
 
Updated file names
Freezeset: dbgap_dnaseq_wes_freezesetv4.txt
Matched Normals: dbgap_dnaseq_wes_matched_normalsv6.txt
 
Path to updated files on Box:
https://pitt.app.box.com/folder/155224100008

Email has been sent out to Katie (Hoadley, Katherine A.) with the above info

Code for Freezeset modification (getting rid of tab and considering latest BAM file for upload)
```
perl -ne 'use strict; use warnings; chomp $_; my @line = split(/\t/, $_); my ($bam, $bai); if($_ =~ /\<tab\>/){($bam) = ($line[8] =~ /(.*?)\<tab\>/); ($bai) = ($line[9] =~ /(.*?)\<tab\>/);} else{$bam = $line[8]; $bai = $line[9];} my $info = join("\t", @line[0..7]); print "$info\t$bam\t$bai\n";' dbgap_dnaseq_wes_freezesetv3.txt > dbgap_dnaseq_wes_freezesetv4.txt
```
Code for Matched Normals modification (getting rid of tab and considering latest BAM file for upload + including Patient id and all BCR barcodes)
```
perl column_match_merge6.pl dbgap_dnaseq_wes_matched_normalsv3.txt dnaseq_ids_master_workbook_01-20-22v2.txt dbgap_dnaseq_wes_matched_normalsv4.txt 1 4

cut -f 4- dbgap_dnaseq_wes_matched_normalsv4.txt > dbgap_dnaseq_wes_matched_normals_ids.txt

cut -f 1-3 dbgap_dnaseq_wes_matched_normalsv4.txt > dbgap_dnaseq_wes_matched_normals_files.txt

paste dbgap_dnaseq_wes_matched_normals_ids.txt dbgap_dnaseq_wes_matched_normals_files.txt > dbgap_dnaseq_wes_matched_normalsv5.txt 

perl -ne 'use strict; use warnings; chomp $_; my @line = split(/\t/, $_); my ($bam, $bai); if($_ =~ /\<tab\>/){($bam) = ($line[6] =~ /(.*?)\<tab\>/); ($bai) = ($line[7] =~ /(.*?)\<tab\>/);} else{$bam = $line[6]; $bai = $line[7];} my $info = join("\t", @line[0..5]); print "$info\t$bam\t$bai\n";' dbgap_dnaseq_wes_matched_normalsv5.txt > dbgap_dnaseq_wes_matched_normalsv6.txt
```

Email copy from Ben Kelly showing to use the latest dated BAM files for samples with multiple BAM files, both for tumor and matched normal samples. Dated: Tuesday, Jan 25, 2022 at 3:45 PM 

```
Ahhh, sorry. I just found the documentation and my initial assumptions about one of the two samples were wrong.  Here is my email back in Jan 2020 referencing what we did, and calling out both of the samples in question:
 
I used the time stamp Aug2019 on the delivery because that is the date we re-processed the samples. We re-sequenced 5 samples (A738_B08, A738_C01, A739_E08, A739_F03, and A739_H07) and generated aligned BAMs for each of the samples. We also generated VCFs for 7 samples. A739_E08 was the only normal tissue sample that was re-sequenced. There were 2 tumor samples (A739_F08 and A739_G08) associated with the normal sample A739_E08 that we also updated VCFs for.
A738_B08 (Tumor) – BAMs and VCFs
A738_C01 (Tumor) – BAMs and VCFs
A739_F03 (Tumor) – BAMs and VCFs
A739_H07 (Tumor) – BAMs and VCFs
A739_E08 (Normal) – BAMS and VCFs
A739_F08 (Tumor) – VCFs
A739_G08 (Tumor) – VCFs
 
So I’m guessing the originals got removed for some of these updated samples at PSC, but not all, and that’s the source of the confusion.  We should use the more recently deposited BAMs and VCFs in both cases.
 
Ben Kelly
Bioinformatics Scientist Manager
The Steve and Cindy Rasmussen Institute for Genomic Medicine
Nationwide Children’s Hospital
```
## 11.2 DNASeq WGS

Sample list was obtained from log2CNA file (with normals) submitted to cBIO portal
```
head -n1 /Users/ras143/Documents/Aurora/cBio/Files_for_cBio/CNV/Anish/with_normals/data_log2CNAv2.txt | cut -f 3- | datamash transpose > sample_list.txt
```
Using latest master spreadsheet for DNA containing patient id, sample identifier, all BCR barcodes, and coord ids, along with BAM filenames, such values for BCR aliquot barcodes in sample_list.txt was obtained. Output filename `master_spreadsheet_sample_list_DNASeq_01-20-22.txt`

path to all bam files for DNASeq WGS is mentioned in file `path_to_bam.txt`. 
 
## 11.3 RNASeq

RNASeq file info for 123 freezeset samples were obtained from Susana's `Supplementary Table 2_03_24_22.xlsx`
Patient and BCR barcode info for the above samples was obtained from master workbook `AuroraPatient_Clin_SampleFiles_Combined_01_20_22.xlsx`
6 normals listed in Susana's `Supplementary Table 2_03_24_22.xlsx` in `Normal tissues study` sheet were included dbGaP upload spreadsheet. These are
AUR-AFE5-NT1-A-1-1	AFE5	AURORA	FF	Normal tissue	Brain
AUR-AFE9-NT1-A-1-1	AFE9	AURORA	FF	Normal tissue	Brain
AUR-AFE6-NT1-A-1-1	AFE6	AURORA	FF	Normal tissue	Lung
AUR-AFE4-NT1-A-1-1	AFE4	AURORA	FF	Normal tissue	Liver
AUR-AE5G-NT1-A-1-1	AE5G	AURORA	FF	Normal tissue	Breast
AUR-AFEC-NT1-A-1-1	AFEC	AURORA	FF	Normal tissue	Breast

Patient and BCR Barcode info was obtained from master workbook `AuroraPatient_Clin_SampleFiles_Combined_01_20_22.xlsx`
Coord id column for all samples was removed because master spreadsheet doesn’t have Coord ids so couldn’t fetch for above normal samples.
File names for only FASTQs and BAMs are mentioned as only raw files need to be uploaded to dbGaP as was discussed in meeting.

The Box path to updated RNASeq dbGaP spreadsheet (File name: barcodes_file_paths_123_n_controls6_RNASeqv9.txt)
https://pitt.app.box.com/folder/155222733252

Codes for generating dbGaP spreadsheet
```
grep -w -F -f bcr_portion_controls_Suppl_table2_03-24-22.txt master_workbook_RNASeq_noVCF_01-20-22.txt > control_barcodes_filenames.txt

> barcodes_file_paths_controls.txt

while read line; do fq1=$(echo "$line" | cut -f 6); fq2=$(echo "$line" | cut -f 7); bam=$(echo "$line" | cut -f 8); bai=$(echo "$line" | cut -f 9); quant=$(echo "$line" | cut -f 10); gene=$(echo "$line" | cut -f 11); gene_norm=$(echo "$line" | cut -f 12); ids=$(echo "$line" | cut -f 1-5); echo -ne "$ids\t$(cut -f 1 file_paths.txt)/$fq1\t$(cut -f 1 file_paths.txt)/$fq2\t$(cut -f 2 file_paths.txt)/$bam\t$(cut -f 2 file_paths.txt)/$bai\t$(cut -f 3 file_paths.txt)/$quant\t$(cut -f 4 file_paths.txt)/$gene\t$(cut -f 5 file_paths.txt)/$gene_norm\n" >> barcodes_file_paths_controls.txt; done < control_barcodes_filenames.txt

cut -f 1-5,7- barcodes_n_coords_file_paths_123_RNASeqv6.txt > barcodes_file_paths_123_RNASeqv7.txt

cat barcodes_file_paths_123_RNASeqv7.txt barcodes_file_paths_controls.txt > barcodes_file_paths_123_n_controls6_RNASeqv8.txt

cut -f 1-9 barcodes_file_paths_123_n_controls6_RNASeqv8.txt > barcodes_file_paths_123_n_controls6_RNASeqv9.txt

```
## 11.4 Methylation

1. Methylation freezeset sample info obtained from Susana's `Supplementary Table 2_03_24_22.xlsx`

3. Patient and BCR barcode info for the above samples was obtained from master workbook `AuroraPatient_Clin_SampleFiles_Combined_01_20_22.xlsx`

3. Portion Barcodes for 6 patients with 2 aliquot each are included with both aliquot info. Following were the portion barcodes

AUR-AFEA-TTM6-A-1-0
AUR-AF98-TTP1-A-1-0
AUR-AERX-TTP1-A-1-0
AUR-AFSO-TTM1-A-8-0
AUR-AF94-TTP1-A-1-0
AUR-ADCB-TTP1-A-13-0

4. Only these controls are mentioned:  All VARI controls + 7 high quality controls mentioned by Toshi in his latest email

7 high quality controls provided by Toshi

AUR-AD9E-NT1-A-2-1-D-A585-37
AUR-AD9G-NT1-A-1-1-D-A531-37
AUR-AD9I-NT1-A-1-1-D-A531-37
AUR-AE5G-NT1-A-1-1-D-A745-37
AUR-AER8-NT1-A-1-1-D-A745-37
AUR-AFE7-NT1-A-1-1-D-A746-37
AUR-AFEC-NT1-A-1-1-D-A746-37

Codes for generating current Methylation dbGaP spreadsheet
```
grep -F -f 7_high_quality_controls_Toshi.txt master_methyl_control.txt | uniq > reqd_methyl_control.txt

grep "VARI" master_methyl_control.txt | uniq >> reqd_methyl_control.txt 

head -n1 master_spreadsheet_methyl_01-20-22.txt | cut -f 1-6 > methyfreezeset_131v2.txt

while read line; do port=$line; awk -v portion=$port -F"\t" '{OFS = "\t"}{if($4 == portion)print $0}' master_spreadsheet_methyl_01-20-22.txt | cut -f 1-6 >> methylfreezeset_131v2.txt; done < <(tail -n+2 methylfreezeset_131.txt | cut -f 4)

uniq methylfreezeset_131v2.txt > methylfreezeset_131v3.txt

paste methylfreezeset_131v3.txt reqd_methyl_control.txt > methylfreezeset_131_n_control.txt

echo -ne "$(head -n1 methylfreezeset_131_n_control.txt)\tLevel1_Red\tLevel1_Grn\n" > dbgap_upload_methyl_03-24-22.txt

while read line; do idat=$(echo "$line" | cut -f 6); grn=$(cut -f 7 master_spreadsheet_methyl_01-20-22.txt | grep ${idat}_Grn.idat); red=$(cut -f 7 master_spreadsheet_methyl_01-20-22.txt | grep ${idat}_Red.idat); echo -ne "$line\t$red\t$grn\n" >> dbgap_upload_methyl_03-24-22.txt; done < <(tail -n+2 methylfreezeset_131_n_control.txt)

```

The reason to keeping info for keeping both aliquots for each of the 6 samples is becasue for generating Level 4 expression, datasets from 2 aliquots were merged.

Please see the following emails from Toshi

```
Hi All,

Please see attached the table we discussed last week.

One other issue is that we generated two datasets for some low-quality FFPE samples and merged them probe-wise in the level4.1 data.
We kept barcodes from the first run in that matrix.
Please see the list of the relevant samples attached. Six samples highlighted in red have the same portion IDs but different aliquot IDs.

I am not sure how that should be reflected in supplementary table 2. 
We need to at least keep all level1, level2, and level3 data for these samples.

Thank you,

Toshi
```
Please see Column J (Note) in `20220318_DNA_Methylation_rerun.xlsx` shared by Toshi with above email. The file is uploaded to Box
https://pitt.app.box.com/file/938285776666

And regarding inclusion of 7 high quality samples

```
i Katie,

We only used the following 7 high-quality normal tissues for our analyses.
They are also included in the level4.1 DNA methylation data matrix.

AUR-AD9E-NT1-A-2-1-D-A585-37
AUR-AD9G-NT1-A-1-1-D-A531-37
AUR-AD9I-NT1-A-1-1-D-A531-37
AUR-AE5G-NT1-A-1-1-D-A745-37
AUR-AER8-NT1-A-1-1-D-A745-37
AUR-AFE7-NT1-A-1-1-D-A746-37
AUR-AFEC-NT1-A-1-1-D-A746-37

I am not sure if we need to upload the rest of the normals we did not use.

Thanks,

Toshi
```
Email from Susana fixing the latest Supplementary Table 2 spreadsheet 

```
Hi Uma,

Yes, I sent you the updated supplementary table 2 on Tuesday. 
However, please find attached a slightly different version fixing a couple of things like column K (methylation number-131) and barcode misspelled that Katie mentioned below.  

Best,

Susana
```
