Welcome to the DonorsChooseAutoScreening wiki!

Team Members: Justin Mao-Jones, Charles Guthrie, Yasumasa Miyamoto, Lucy Wang

The aim of this project was to build a tool that could automatically screen new submissions to DonorsChoose.org.  More specifically, this was a binary classification of essays and itemized lists associated with each submission.  The purpose of this wiki is to provide an overview of the modeling and analysis performed.

### DonorsChoose Overview
[DonorsChoose.org](www.donorschoose.org) is an online donation marketplace that connects teachers to donors. From the Donors Choose about page, “Public school teachers post classroom project requests which range from pencils for poetry to microscopes for mitochondria,” and individual donors give to projects that appeal to them. Since inception in 2000, Donors Choose has channeled over $283 million in funding and hosted over 700,000 projects on its website with 70% of projects fully funded. 

In order to ensure the integrity of its website and hosted projects, Donors Choose employs a “small army” of 50 volunteers to screen projects that teachers submit. Proposals that meet screening requirements are posted and the rest are sent back to teachers for revisions. Unfortunately, this screening process is labor-intensive, and the number of proposals is growing. 

Our team sought to develop a method for reducing this workload with an automated screening process. This idea forms the basis of our project.

The auto-screening process would approve as many “good” proposals as it could find while flagging the remainder for manual review.