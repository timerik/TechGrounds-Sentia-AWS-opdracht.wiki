# Welcome to the TechGrounds-Sentia-AWS-opdracht wiki!

**Assignment formulated by TechGrounds:**

## Portfolio Project

### Introduction:

So far, you’ve mostly done relatively small exercises that focus on one or a few services. This is great when learning about new concepts, but it is not real work experience. That will change today.
In this project, the work environment is as real as possible. That means you have to deal with company policies, requirements from the end user, and co-workers. The project will take 3 weeks, and you won’t change teams halfway through, so be nice to each other.

Keep in mind that reading up on a certain technology or concept is called ‘researching’, and it is productive, even if you’re not actively building something.

The project is a real assessment done by Sentia, one of our hiring partners. By using this assessment as our project, you will learn what is required as a cloud consultant or cloud developer.

In addition to the assessment listed below, you will work in a scrum team with 1-week sprints, following all the rituals and meetings. Before you start, make sure to take enough time in the sprint planning to plan the process.

_Scenario:_
Find the scenario in the link below:

https://github.com/sentialabs/public-cloud-recruitment/blob/master/ASSIGNEMENT.md

**We are making one change to the above assignment: please use a DynamoDB table instead of an ElasticSearch cluster.**

_Company policies:_
- Teams must work using the scrum methodology, including all the rituals and meetings.
- For new teams, one developer is chosen as scrum master. This is a double role, so they are developer and scrum master at the same time. They remain 
  scrum master for the entire duration of the project. A scrum master gets a 50% pay raise (for a total of €0 x 150% = €0).
- Your Learning Coach is the Product Owner. 
- Resources must be tagged properly with the following tags. Resources that are not properly tagged might randomly get deleted. The Cloud Team is not 
  responsible for any lost data when you do not comply with these rules.

**Key**  -                             **Value**  
Project  -                             devops  
Team     -                              your team name here  

_Above tagging is only applicable when the TG EDU AWS environment is used. It's not applicable when using your own AWS account.__

_Deliverables:_
The deliverables are listed in the assignment in github. Additionally, your team has to do a short presentation (ca. 10-15 mins) on the final product at the end of the third week.  


## Design considerations

**Note:**
The process or procedure itself of migration from the on-premises equipment towards the Cloud, **is out of scope**.

### Customer - As Is
Client is currently hosting a customer facing web application on their on premise emnvironment based on a NodeJS application behind an NGINX reverse proxy. They are ustilizing a MongoDB cluster for storing data as well as an FTP server for document storage. They also maintain a cron server, mostly Bash and Python scripts, relevant to a small amount of jobs that need to be executed a few times per day (no more than once per hour). All the above services are hosted on several virtual machines.

The customer currently has 3 environements, namely Test, Acceptance and Production.

There is a hard requirement for exporting all application and infrastructure logs to an ElasticSearch Cluster. The customer needs to have access to the Kibana dashboard within their headquarters but the cluster/dashboard should not be publically accessible.


### Customer - To Be
- Deliver **I**nfrastructure **a**s **C**ode (IaC) in Azure or AWS.  
**Choosen:** AWS as we have little knowledge of AWS and no knowledge of Azure.

The solution needs to:
- (must) be scalable and flexible.  
**Choosen:** Building it in the Cloud (AWS) making use of as much managed services as possible, makes it, per defenition, scalable and flexible!

- (must) utilize managed services as much as possible.  
**Choosen:** using Beanstalk , DocumentDB, CloudWatch, Lambda, Althena and QuickSight  

- (nice to have) be modernized during this migration in terms of infrastucture technologies used.  
  **Choosen:** _we did not pay attention to this aspect_  

- Cost optimization should be applied when necessarty, even if a few application related modifications are necessary.  
  **Choosen:** _we did not pay much attention to this aspect_
           _Only: MongoDB could be replaces by DocumentDB_

- MongoDB cluster for storing (application)data  
  **Choosen:** DocumentDB will handle this  

- FTP server for document storage.  
  **Choosen:** sFTP function to upload to DocumentDB  

- cron server; mostly Bash and Python scripts, relevant to a small amount of jobs that need to be executed a few times per day (no more than once per 
  hour).  
  **Choosen:** Lambda function to handle cron  

- There is a **hard requirement** for exporting all application and infrastructure logs to an ElasticSearch Cluster.  
  _Modification was that TechGrounds not supports ElasticSearch cluster; instead DynamoDB was proposed._  
  **Choosen:** using of AWS Althena and AWS QuickSight **(not explicitly discussed with the Product Owner)**  

- The customer needs to have access to the Kibana dashboard within their headquarters but the cluster/dashboard should not be publically accessible.  
  **Choosen:** VirtualPrivateGateway (VPG) to enable only customer to access the **QuickSight dashboard.**  
   
- Environment isolation is important, but some shared services would be acceptable if they result in major cost reduction. 
  The customer currently has 3 environements, namely Test, Acceptance and Production.  
  **Choosen:** The Test, Acceptance and Production environments are build in CloudFormation and initially an exact copy of eachother. Via parameters/tags 
    in the CF template can be chosen which environment to deploy.  

### Choosen Managed Services:  
**Beanstalk** -                                               webserver based on a NodeJS application behind an NGINX reverse proxy  
**DocumentDB** -                                              replaces the MonogDB cluster for storing application data and for document storage (sftp 
                                                              upload)  
**CloudWatch** -                                              monitors service health  
**Lambda (EventAnalyser), Althena and QuickSight** -          replaces the ElasticSearch Cluster (DynamoDB) and Kibana/Grafana dashboard  
**Lambda (Cronjobs)** -                                       handling of the cronjobs  

_Beanstalk:_  
AWS Elastic Beanstalk is a managed service that allows you to upload code of your web application along with environment configurations, which will then allow Elastic Beanstalk to automatically provision and deploy the appropriate and necessary resources required within AWS to make the web application operational  

_DocumentDB:_  
Amazon DocumentDB (with MongoDB compatibility) is a database service that is purpose-built for JSON data management at scale, fully managed and integrated with AWS, and enterprise-ready with high durability  

_CloudWatch:_  
CloudWatch collects monitoring and operational data in the form of logs, metrics, and events, providing you with a unified view of AWS resources, applications, and services that run on AWS and on-premises servers  

_Lambda (EventAnalyser), Althena and QuickSight:_  
   >_AWS Lambda:_   
>    Is a serverless computing service provided by Amazon Web Services (AWS). ... The concept of “serverless” computing refers to not needing to maintain 
>    your own servers to run these functions. AWS Lambda is a fully managed service that takes care of all the infrastructure for you  

>    _AWS Althena:_  
>    AWS Athena is an interactive query service that makes it easy to analyze data in Amazon S3 using standard SQL. Athena is serverless, so there is no 
>    infrastructure to manage, and you pay only for the queries that you run  

>    _Amazon QuickSight:_  
>    Amazon QuickSight is a scalable, serverless, embeddable, machine learning-powered business intelligence (BI) service built for the cloud. QuickSight 
>    lets you easily create and publish interactive BI dashboards that include Machine Learning-powered insights. QuickSight dashboards can be accessed 
>    from any device, and seamlessly embedded into your applications, portals, and websites  

_Lambda (Cronjobs)_  
See above  


## Approach

We spend quite a lot of time on exploring how to build the solution in AWS. There are 2 ways of building: using CDK (code development kit) or building the IaC template using CloudFormation. 

_The (AWS) documentation alone was (for us) not sufficient enough to master the way to build this solution in a CF template. That's why we invested in 2 online Udemy AWS courses:_
 1. AWS Cloud Developer (chapter 18 is about CF); https://www.udemy.com/course/aws-certified-developer-associate-dva-c01/
 2. AWS CloudFormation Masterclass for more detailed information; https://www.udemy.com/course/aws-cloudformation-master-class/    


## High level design  

See the picture below: 

![Designplaatje devops project](https://i.imgur.com/0QNGyIx.jpeg)


This is what it looks like in CloudFormation:

![Plaatje in CloudFormation](https://i.imgur.com/ABPNlF1.png)

  
## CloudFormation Template  

Below the high-level template. The properties of the resources (starting from line 393) still needs to be further detailed.  

https://pastebin.com/TGFGwLvq  


## In template required properties  

See AWS documentation which properties per resource are required: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html  


### VPC required properties (line 395 in template)    

CidrBlock  
The primary IPv4 CIDR block for the VPC.  
**Required: Yes**  
Type: String  
Update requires: Replacement  


### Internet Gateway required properties (line 406 in template)  

Tags  
Any tags to assign to the internet gateway.  
**Required: No**  
Type: List of Tag  
Update requires: No interruption  


### BeanStalkApp required properties (line 414 in template)  

**No** required properties  


### DocumentDB required properties (line 426 in template)  

MasterUsername  
The name of the master user for the cluster  
Constraints:  
Must be from 1 to 63 letters or numbers  
The first character must be a letter  
Cannot be a reserved word for the chosen database engine  
**Required: Conditional**  
Type: String  
Update requires: Replacement  


### SubnetDocDB required properties (line 456 in template)  

DBSubnetGroupDescription  
The description for the subnet group  
**Required: Yes**  
Type: String  
Update requires: No interruption  

SubnetIds  
The Amazon EC2 subnet IDs for the subnet group  
**Required: Yes**  
Type: List of String  
Update requires: No interruption  


### CloudWatchBeanStalk required properties (line 473 in template)  
**????**  


### EventAnalyzerLambda required properties (line 491 in template)  
**ToDo**  


### S3BucketCSV required properties (line 505 in template)  
**ToDo**  


### AthenaCatalog required properties (line 539 in template)  
**ToDo**  


### QuickSightAthena required properties (line 554 in template)  
**ToDo**  


### PrivateSubnetAthena required properties (line 574 in template)  
**ToDo**  


### VPGQuickSight required properties (line 591 in template)  
**ToDo**  


### CustomerGateway required properties (line 603 in template)  
**ToDo**  


### TimeBasedEventsCloudwatch required properties (line 614 in template)  
**ToDo**  


### CronJobsLambda required properties (line 648 in template)  
**ToDo**  


### sFTPS3 required properties (line 662 in template)  
**ToDo**  


### S3IntelligentTiering required properties (line 675 in template)  
**ToDo**  


### S3BucketPolicy required properties (line 706 in template)  
**ToDo**  


### SecurityGroupBeanstalk80 required properties (line 714 in template)  
**ToDo**  


### SecurityGroupExternal required properties (line 729 in template)  
**ToDo**  


###  EC2VPCG1AZ68 required properties (line 744 in template)  
**ToDo**  


###  EC2NG4C36O required properties (line 752 in template)  
**ToDo**  


###  EC2VPCG3540Q required properties (line 762 in template)  
**ToDo**  
  
  
  
## Team We Are The Champions - Cloud cohort5

**Team-members:**  
Antony ter Horst  
Sandeep Budhram  
Erik Tim  
Antonio Gario

