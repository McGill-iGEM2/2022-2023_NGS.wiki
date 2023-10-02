# Introduction
Next-generation sequencing is a high-throughput technology that can perform massive parallel sequencing of multiple DNA fragments. It is an improvement on Sanger sequencing, and is able to capture a broader spectrum of mutations, including copy number variants and structural variants, which previously required additional assays to be identified. NGS is used to perform either whole genome sequencing (WGS) or whole exome sequencing (WES), in which the non-coding regions of the genome are excluded, allowing for the identification of disease-causing variants.

Within NGS is the annotation and identification of genetic variants. The following pages will document a detailed overview of the identification process as well as the challenges encountered and how we resolved them.

## Table of Contents
1. [Pipeline Overview](1.-Pipeline-Overview.md)

A description of the overarching NGS pipeline, the steps involved, and the justification behind them. 

2. [Using of the Script Directory](2.-Usage.md)

Inside the `script` directory are a series of `bash` files that can be run on a local computer. This page details their usage and flags.

3. [Troubleshooting](3.-Troubleshooting.md)

A summary of the main problems encountered and their resolution. 

4. [References](4.-References.md)

Databases, papers, and various online resources we referenced throughout the development of the pipeline.