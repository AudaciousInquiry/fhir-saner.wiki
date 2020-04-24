4/24/2020:

Please review Sample Hospital Data

First Cope [CSV to MeasureReport](https://github.com/AudaciousInquiry/cope-csv-to-measurereport) is functional.

Next steps is to build a FHIR Operation Endpoint

4/22/2020:

Recordings and presentations for the SANER Testing Track are posted on [HL7 Confluence](https://confluence.hl7.org/display/FHIR/2020-05+Situation+Awareness+for+Novel+Epidemic+Response)

4/17/2020:
1. Reviewed "Volume I" content with John Moerhke, path forward for actors/transactions is clearer and will be updated this weekend.
2. MeasureReport examples completed sufficiently to begin work on Profile for MeasureReport, should be checked in later today.
3. Deadlines for [Ballot recorded]()

4/15/2020:
1. Ongoing work to clean up Measures section continues.  We have examples using data from The Covid Tracking Project for the guide, and also entire history by state for testing.  Targeted for end of week.
2. First few chapters are being reworks to remove Bed/Location and revise with transactions using MeasureReport.
3. First working version of CSV Cope is almost ready to be pushed to a [new repo](https://github.com/AudaciousInquiry/cope-csv-to-measurereport).
4. Project is gaining attention: Appears in two decks being presented to HITAC today ([EHRA](https://www.healthit.gov/sites/default/files/facas/2020-04-15_Cherie_Holmes-Henry_EHRA_Presentation.pdf) and [Epic](https://www.healthit.gov/sites/default/files/facas/2020-04-15_Jackie_Gerhart_Epic_Presentation.pdf))
5. Ai's [press release](https://ainq.com/ai-launches-the-saner-project/) went out earlier this week.
6. Connectathon registration page [is online](https://www.hl7.org/events/fhir/connectathon/2020/05/).

4/10/2020:
* Connectathon planning is beginning.  The Connectathon Track page is here: https://confluence.hl7.org/display/FHIR/2020-05+Situation+Awareness+for+Novel+Epidemic+Response
* The SANER Project is participating in the [BU Resiliency Challenge](http://www.bu.edu/spark/2020/04/01/bu-spark-launches-resiliency-challenge/), Keith is a mentor, we may soon have other participants joining the project to help build Copes. 

4/08/2020:
* Introducing [Ryan Argentieri](https://www.linkedin.com/in/ryan-dempsey-argentieri-13b9763/), our ONC Liaison
* SANER in the News
  + [HISTalk](https://histalk2.com/2020/04/07/news-4-8-20/)
  + [Politico](https://www.politico.com/news/2020/04/07/kushner-coronavirus-surveillance-174165)
* Connectathon planning begins today

4/01/2020:
* 100+ pages of implementation guidance, educational content and example resources and documentation
* Open Source sample Generator (contributed by Microsoft)
* Two FHIR Servers deployed with test data (HAPI on FHIR and Microsoft’s FHIR Server)
* 22 Measures defined for CDC NHSN and FEMA Reporting

3/29/2020:
1. Over the weekend the build was reworked to address changes from Group to MeasureReport.
   That work is complete, now we are going back to investigate current CI Build Issues.
2. Keith participated in the DataVant Pandemic Response Hackathon this weekend.  Due
   to technical issues, we did not finish a submission, but do have [a report](images/DataVant%20Pandemic%20Response%20Hackathon%20Report.pdf)
3. A PDF of the [first draft](images/monday.pdf) and [the sunday build](singlepage.pdf)
   are also available. These are very rough, but do let you access the content on an
   e-Reader.

3/27/2020:
1. Gino, Carl, and Josh (Microsoft team) has populated two servers with sample data for both Group and MeaureReport approaches.
   https://covid19-under-fhir.smilecdr.com/baseR4 and http://prototype-erp-fhir.azurewebsites.net/

3/26/2020:
1. Build has been restructured to support community participation.
2. FHIR Build not working just yet, problems on Sushi side, bugs reported on [obeys](https://github.com/FHIR/sushi/issues/299) and [template in ig.ini](https://github.com/FHIR/sushi/issues/299)
3. HL7 PA PSS has passed it's first hurdle, committee approval.
4. Gino Canessa has created resource example creation tool and samples with Group and MeasureReport, and Carl Anderston has created a tool for loading these resources into a FHIR server https://github.com/microsoft-healthcare-madison/learning-spike-erp/
5. We have [user stories](../labels/User%20Story) and a [project board](../projects)
6. John Moehrke has agreed to take ownership of Security Concerns section.
7. Still looking to automate comments to issues while project is under development.

3/25/2020:
Presently we are working on getting out a new build that is disconnected from our automation process so that others can readily contribute.  I (Keith) have some core content building utilities that aren't in the repo because I haven't even documented how to run them ... and I'm mostly done with them for now for this guide.

Graham Grieve and Josh Mandel have already done some work to get the IG Build tool to run Sushi, once that's all set we can let the IG Builder go to work on Sushi files.

I'm looking at trying to add an automatic commenting feature to the content.