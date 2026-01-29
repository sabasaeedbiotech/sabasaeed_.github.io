---
title: "Week 2 — DNA Read, Write, & Edit"
linkTitle: "Week 2 (Feb 10)"
weight: 120
---

![cover image](featured-gel-art-crown.png?width=75vw)

This week explores the **read–write–edit** toolkit: sequencing and synthesis workflows, restriction digests and gel electrophoresis, and early genome-editing frameworks.

<!--more--><!--this marks the end of "description" text-->


<!-------------------- BEGIN STANDARD LECTURE/RECITATION/LAB BLOCK ---------------------->
<div class="notices-sidebyside">
{{% notice style="blue" title="Lecture (Tues, Feb 10)" %}}

The Lecture recording will be posted here when Zoom releases it.
<!-- replace the above placeholder line with the line (with correct link):
 !--		[:arrow_forward: Class recording](https://mit.zoom.us/rec/share/...)
 !-- if you feel like it you can also list 2-3 of the main topics covered. -->
<!-- on the off chance we have slides, link them here as well. -->

{{% /notice %}}
{{% notice style="cyan" title="Recitation (Wed, Feb 11)" %}}

Focusing on Central Dogma, DNA sequence maneuvering on Benchling, and ordering genes from Twist.

The Recitation recording and recitation slides will be posted here when Zoom releases it.
<!-- replace the above "will be posted" line with the below two blank-line-separated lines:
 !--		[:arrow_forward: Recitation recording](https://mit.zoom.us/rec/share/...)
 !--
 !--		[:computer: Recitation slides](https://docs.google.com/presentation/d/e/...)
 !-- to get the slides url, in google slides/docs/sheets: File -> Share -> Publish to Web & paste the provided URL as the () links here.
 !-- if you feel like it you can also list 2-3 of the main topics covered. -->

{{% /notice %}}
{{% notice style="magenta" title="Lab" icon="flask" %}}

Visit this week's [**Lab page**](lab/) to see Lab details.

<br>

{{% /notice %}}
</div>
<!--------------------- END STANDARD LECTURE/RECITATION/LAB BLOCK ----------------------->


## {{% icon list-ol %}} Homework &mdash; DUE AT START OF FEB 17 LECTURE

{{% notice style="primary" icon="question" title="Questions?" %}}
MIT / Harvard students: htgaa2025-TAs@media.mit.edu\
Global students: htgaa2025-globalTAs@media.mit.edu
{{% /notice %}}

### Documentation

Make sure to document every step of the in-silico and lab experiments. Make sketches, screenshots, notes, drawings - anything that helps you - and others understand the experiment.

Your Documentation should help you - and others - to understand the topic. Don’t be afraid to add things that don’t work. Show your failures - and how you overcame them. Your Documentation should be a description of the amazing journey you are on!

{{% who-must-do MH="Required" CL="Required" %}}

### Part 0: Basics of Gel Electrophoresis

Attend or watch all lecture and recitation videos. Optionally watch bootcamp.

### Part 1: Benchling & In-silico *Gel Art*


<!-- ****************************** THIS LINKS TO A 2024 LAB WRITEUP. SHOULD IT??? ****************************** -->

*See the [Gel Art: Restriction Digests and Gel Electrophoresis](https://docs.google.com/document/d/1TTZiQ79mN4w9euS2bycKIc9f0U0BC7MuvJ7_hW_7qcg/edit#heading=h.jyt74412izch) protocol for details. Overview:*

* Make a free account at [benchling.com](http://benchling.com)
* Import the [Lambda DNA](https://www.neb.com/products/n3011-lambda-dna#Product%20Information).
* Simulate Restriction Enzyme Digestion with the following Enzymes:
  * *EcoRI*
  * *HindIII*
  * *BamHI*
  * *KpnI*
  * *EcoRV*
  * *SacI*
  * *SalI*
* Create a pattern/image in the style of Paul Vanouse’s [Latent Figure Protocol](https://www.paulvanouse.com/lfp.html) artworks.

### Part 2: Gel Art - Restriction Digests and Gel Electrophoresis

{{% who-must-do MH="Required" CL="Optional (for those with Lab access)" %}}


<!-- ****************************** AGAIN THIS LINKS TO A 2024 LAB WRITEUP. SHOULD IT??? ****************************** -->

Perform the lab experiment you designed in Part 1 and outlined in the [Gel Art: Restriction Digests and Gel Electrophoresis](https://docs.google.com/document/d/1TTZiQ79mN4w9euS2bycKIc9f0U0BC7MuvJ7_hW_7qcg/edit#heading=h.jyt74412izch) protocol.

### Part 3: DNA Design Challenge

{{% who-must-do MH="Required" CL="Required" %}}

***3.1.		Choose your protein.***

In recitation, we discussed that you will pick a protein for your homework that you find interesting. Which protein have you chosen and why? Using one of the tools described in recitation (NCBI, UniProt, google), obtain the protein sequence for the protein you chose.

*[Example from our group homework, you may notice the particular format &mdash; The example below came from UniProt]*

> `>sp|P03609|LYS_BPMS2 Lysis protein OS=Escherichia phage MS2 OX=12022 PE=2 SV=1 METRFPQQSQQTPASTNRRRPFKHEDYPCRRQQRSSTLYVLIFLAIFLSKFTNQLLLSLL EAVIRTVTTLQQLLT`

***3.2.		Reverse Translate: Protein (amino acid) sequence to DNA (nucleotide) sequence.***

The Central Dogma discussed in class and recitation describes the process in which DNA sequence becomes transcribed and translated into protein. The Central Dogma gives us the framework to work backwards from a given protein sequence and infer the DNA sequence that the protein is derived from. Using one of the tools discussed in class, NCBI or online tools (google “reverse translation tools”), determine the nucleotide sequence that corresponds to the protein sequence you chose above.

*[Example: Get to the original sequence of phage MS2 L-protein from its genome [phage MS2 genome - Nucleotide - NCBI](https://www.ncbi.nlm.nih.gov/nuccore/V00642)]*

> Lysis protein DNA sequence\
> `atggaaacccgattccctcagcaatcgcagcaaactccggcatctactaatagacgccggccattcaaacatgaggattacccatgtcgaagacaacaaagaagttcaactctttatgtattgatcttcctcgcgatctttctctcgaaatttaccaatcaattgcttctgtcgctactggaagcggtgatccgcacagtgacgactttacagcaattgcttacttaa`

***3.3.		Codon optimization.***

Once a nucleotide sequence of your protein is determined, you need to codon optimize your sequence. You may, once again, utilize google for a “codon optimization tool”. In your own words, describe why you need to optimize codon usage. Which organism have you chosen to optimize the codon sequence for and why?

*[Example from [Codon Optimization Tool | Twist Bioscience](https://www.twistbioscience.com/resources/digital-tools/codon-optimization-tool) while avoiding Type IIs enzyme recognition sites BsaI, BsmBI, and BbsI]*

> Lysis protein DNA sequence with Codon-Optimization\
> `ATGGAAACCCGCTTTCCGCAGCAGAGCCAGCAGACCCCGGCGAGCACCAACCGCCGCCGCCCGTTCAAACATGAAGATTATCCGTGCCGTCGTCAGCAGCGCAGCAGCACCCTGTATGTGCTGATTTTTCTGGCGATTTTTCTGAGCAAATTCACCAACCAGCTGCTGCTGAGCCTGCTGGAAGCGGTGATTCGCACAGTGACGACCCTGCAGCAGCTGCTGACCTAA`

***3.4.		You have a sequence! Now what?***

What technologies could be used to produce this protein from your DNA? Describe in your words the DNA sequence can be transcribed and translated into your protein. You may describe either cell-*dependent* or cell-*free* methods, or *both*.

***3.5.		[Optional] How does it work in nature/biological systems?***

1. Describe how does a single gene code for multiple proteins at the transcriptional level?
2. Try aligning the DNA sequence, the transcribed RNA, and also the resulting translated Protein!!! See example below.

*[Example shows the biomolecular flow in central dogma from DNA to RNA to Protein] Special note that all “T” were transcribed into “U” and that the 3-nt codon represent 1-AA.*


{{< figure src="image1.png" alt="" caption="Rearranged snapshot of MS2 L-protein information flow from DNA to RNA to Protein. Captured from Ice’s Benchling and stitched together in a ppt" >}}


### Part 4: DNA Read/Write/Edit

#### 4.1 DNA Read

**(i) What DNA would you want to sequence (e.g., read) and why?**  This could be DNA related to human health (e.g. genes related to disease research), environmental monitoring (e.g., sewage waste water, biodiversity analysis), and beyond (e.g. DNA data storage, biobank).

{{< figure src="image4.png" alt="" caption="DNA-based digital data storage technology. Source: Archives in DNA: Workshop Exploring Implications of an Emerging Bio-Digital Technology through Design Fiction - Scientific Figure on ResearchGate. Available from: [https://www.researchgate.net/figure/DNA-based-digital-data-storage-technology_fig1_353128454](https://www.researchgate.net/figure/DNA-based-digital-data-storage-technology_fig1_353128454) [accessed 11 Feb 2025]" >}}

**(ii) In lecture, a variety of sequencing technologies were mentioned. What technology or technologies would you use to perform sequencing on your DNA and why?**  Also answer the following questions:

1. Is your method first-, second- or third-generation or other? How so?
2. What is your input? How do you prepare your input (e.g. fragmentation, adapter ligation, PCR)? List the essential steps.
3. What are the essential steps of your chosen sequencing technology, how does it decode the bases of your DNA sample (base calling)?
4. What is the output of your chosen sequencing technology?

#### 4.2 DNA Write

**(i) What DNA would you want to synthesize (e.g., write) and why?**  These could be individual genes, clusters of genes or genetic circuits, whole genomes, and beyond. As described in class thus far, applications could range from therapeutics and drug discovery (e.g., mRNA vaccines and therapies) to novel biomaterials (e.g. structural proteins), to sensors (e.g., genetic circuits for sensing and responding to inflammation, environmental stimuli, etc.), to art (DNA origamis). If possible, include the specific genetic sequence(s) of what you would like to synthesize! You will have the opportunity to actually have Twist synthesize these DNA constructs! :)

*See some famous examples of DNA design*

{{< figure src="image2.png" alt="" caption="DNA origami by Paul W. K. Rothemund, California Institute of Technology, 2004. 100 nanometers in diameter." >}}

**(ii) What technology or technologies would you use to perform this DNA synthesis and why?** Also answer the following questions:

1. What are the essential steps of your chosen sequencing methods?
2. What are the limitations of your sequencing method (if any) in terms of speed, accuracy, scalability?

#### 4.3 DNA Edit

(i) What DNA would you want to edit and why? In class, George shared a variety of ways to edit the genes and genomes of humans and other organisms. Such DNA editing technologies have profound implications for human health, development, and even human longevity and human augmentation. DNA editing is also already commonly leveraged for flora and fauna, for example in nature conservation efforts, (animal/plant restoration, de-extinction), or in agriculture (e.g. plant breeding, nitrogen fixation). What kinds of edits might you want to make to DNA (e.g., human genomes and beyond) and why?

{{< figure src="image3.png" alt="" caption="Colossal, Biosciences Inc., biotechnology company that leverages genetic engineering to working to de-extinct various historic animals, such as the woolly mammoth." >}}

**(ii) What technology or technologies would you use to perform these DNA edits and why?** Also answer the following questions:

1. How does your technology of choice edit DNA? What are the essential steps?
2. What preparation do you need to do (e.g. design steps) and what is the input (e.g. DNA template, enzymes, plasmids, primers, guides, cells) for the editing?
3. What are the limitations of your editing methods (if any) in terms of efficiency or precision?

--------------------------------------------------------------------------------------------------------------------------------

## {{% icon book-open %}} Reading & Resources

### Resources
* **DNA Sequencing at 40: Past, Present, and Future (2017)** Shendure, J., Balasubramanian, S., Church, G. *et al.* [https://doi.org/10.1038/nature24286](https://doi.org/10.1038/nature24286)
* **DNA Synthesis Technologies to Close the Gene Writing Gap (2023),** Hoose, A., Vellacott, R., Storch, M. *et al.* [https://doi.org/10.1038/s41570-022-00456-9](https://doi.org/10.1038/s41570-022-00456-9)
* **Recombineering and MAGE (2021),** Wannier T, et al. Nat Rev Methods Primers, [https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9083505/](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9083505/)
* **CRISPR Technology: A Decade of Genome Editing is Only the Beginning,** Wang, Doudna, *et al.,* [https://www.science.org/doi/10.1126/science.add8643](https://www.science.org/doi/10.1126/science.add8643)

### Databases
* GenBank overview: [https://www.ncbi.nlm.nih.gov/genbank/](https://www.google.com/url?q=https://www.ncbi.nlm.nih.gov/genbank/&sa=D&source=editors&ust=1614110862087000&usg=AOvVaw2oyHkqdtsBrwksNdG3U_yk)
* NCBI: ****[https://www.ncbi.nlm.nih.gov/genome/](https://www.google.com/url?q=https://www.ncbi.nlm.nih.gov/genome/&sa=D&source=editors&ust=1614110862088000&usg=AOvVaw0SYx8YNG6J4U18zFHHSgD3)
* Ensembl: [https://useast.ensembl.org/index.html](https://www.google.com/url?q=https://useast.ensembl.org/index.html&sa=D&source=editors&ust=1614110862089000&usg=AOvVaw3mamyUVNQtAssT18_nU-CS)
* UCSC Genome Browser: [https://genome.ucsc.edu/](https://www.google.com/url?q=https://genome.ucsc.edu/&sa=D&source=editors&ust=1614110862089000&usg=AOvVaw1y7ptLqp0wsN9GXMhiUQ12)
* [https://arep.med.harvard.edu/gmc/protect.html](https://arep.med.harvard.edu/gmc/protect.html)

### Editors and tutorials
- CRISPR/Cas9
    - Short tutorial for designing gRNAs: [https://blog.addgene.org/how-to-design-your-grna-for-crispr-genome-editing](https://www.google.com/url?q=https://blog.addgene.org/how-to-design-your-grna-for-crispr-genome-editing&sa=D&source=editors&ust=1614110862090000&usg=AOvVaw3yz8RsjSCF9VcUPcqmEpvo)
    - Benchling specific tutorial for designing gRNAs: [https://help.benchling.com/en/articles/670980-design-guide-rnas-grnas](https://www.google.com/url?q=https://help.benchling.com/en/articles/670980-design-guide-rnas-grnas&sa=D&source=editors&ust=1614110862091000&usg=AOvVaw2VweODjUNvqmrZpykOE_yn)
    - List of Cas editors and their PAM sites: [https://www.synthego.com/guide/how-to-use-crispr/pam-sequence](https://www.synthego.com/guide/how-to-use-crispr/pam-sequence)
- Base Editors
    - Base editors contain a nicking or dead Cas9 enzyme fused to a deaminase.
        a.) PAM requirement: Base editors contain a nicking or dead Cas9 enzyme fused to a deaminase. For designing your guide RNA for base editing you will therefore have a PAM requirement like you would have for any Cas9 experiment.
        b.) Deamination window: An additional design constraint is that the sequence window in which deamination occurs is only a few base pairs long. You can find information on the deamination windows in the review below (even though some new editors are not included).
        - BE4 and ABE7.10 are good starting points and both use SpCas9 with NGG Pam requirement. Base editors with other PAM sites have been constructed too.
    - Review of base editors (2018) including a list of all base editors, their editing window and PAM requirement: [https://www.nature.com/articles/s41576-018-0059-1?WT.feed_name=subjects_animal-biotechnology](https://www.google.com/url?q=https://www.nature.com/articles/s41576-018-0059-1?WT.feed_name%3Dsubjects_animal-biotechnology&sa=D&source=editors&ust=1614110862093000&usg=AOvVaw3eybCmsWKL-1Ane621y7Fz)
- Other editors:
    - Prime editor [https://www.nature.com/articles/s41586-019-1711-4](https://www.google.com/url?q=https://www.nature.com/articles/s41586-019-1711-4&sa=D&source=editors&ust=1614110862094000&usg=AOvVaw0mH_SYjEmLvAR7nqU13r9h)
        - Tutorials/tools:
            - [https://primeedit.nygenome.org/](https://www.google.com/url?q=https://primeedit.nygenome.org/&sa=D&source=editors&ust=1614110862094000&usg=AOvVaw08lVIrYyiOLcvIeqh5L9BE)
            - [https://www.nature.com/articles/s41551-020-00622-8](https://www.google.com/url?q=https://www.nature.com/articles/s41551-020-00622-8&sa=D&source=editors&ust=1614110862095000&usg=AOvVaw1FXWX5CaC7IvMDY_eL6yOP)
            - [http://pegfinder.sidichenlab.org/](https://www.google.com/url?q=http://pegfinder.sidichenlab.org/&sa=D&source=editors&ust=1614110862095000&usg=AOvVaw3nuDZ2II8wy6kN0GWJbOrg)
    - TALEN
        For TALENs, you can assume no sequence restrictions -- One of the technology’s previous restrictions was a T starting base, but this has since been overcome. In contrast to the CRISPR/Cas technologies above, your DNA sequence is recognized through interactions between the DNA and the TALEN: each TAL in the array recognizes one base.
        > Note: In order to introduce a double strand break, you will need to design to TALENs targeting the opposing strands.
        - Short guide: [https://www.addgene.org/talen/guide/](https://www.google.com/url?q=https://www.addgene.org/talen/guide/&sa=D&source=editors&ust=1614110862096000&usg=AOvVaw05Vf2VHca1UyBro_FKhKvW)
        - One of the available design resources: [https://tale-nt.cac.cornell.edu/node/add/talen](https://tale-nt.cac.cornell.edu/node/add/talen)
        - Directed evolution for overcoming starting base restriction:[https://academic.oup.com/nar/article/41/21/9779/1276340](https://www.google.com/url?q=https://academic.oup.com/nar/article/41/21/9779/1276340&sa=D&source=editors&ust=1614110862097000&usg=AOvVaw0OoFVBTrircqMktS8LmCv9)

### Additional Resources:
- Gel Purification of DNA: after DNA gel electrophoresis, cutting a band of DNA out of the agarose gel allows isolation and purification of a specific DNA fragment:
    - [**Addgene: Protocol - How to Purify DNA from an Agarose Gel**](https://www.addgene.org/protocols/gel-purification/)
- Overview of synthetic, unnatural organisms using recoding:
    - [Synthetic genomes with altered genetic codes (2020)](https://www.sciencedirect.com/science/article/pii/S2452310020300391)
- DNA recorders, Sense+Read+Write:
    - [Lineage tracing and analog recording in mammalian cells by single-site DNA writing (2021)](https://www.nature.com/articles/s41589-021-00769-8)
- Molecular electronics, integrating single molecules into electronic chips:
    - [Molecular electronics sensors on a scalable semiconductor chip: A platform for single-molecule measurement of binding kinetics and enzyme activity (2022)](https://pubmed.ncbi.nlm.nih.gov/35074874/)
- Review of genome editors (zinc finger nucleases, TALENs, CRISPR) at the time CRISPR was emerging as editing technology: [https://www.cell.com/trends/biotechnology/pdf/S0167-7799(13)00087-5.pdf](https://www.google.com/url?q=https://www.cell.com/trends/biotechnology/pdf/S0167-7799(13)00087-5.pdf&sa=D&source=editors&ust=1614110862097000&usg=AOvVaw3LFYNTJTsdHnC-C_uGbdme)
- Clinical trials of genome-editing therapies: [https://www.nature.com/articles/d41573-020-00096-y](https://www.google.com/url?q=https://www.nature.com/articles/d41573-020-00096-y&sa=D&source=editors&ust=1614110862098000&usg=AOvVaw1hA22woWNw_Cv_pUDDoxig)
