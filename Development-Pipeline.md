# About
The Development Pipeline gives the project a structure and order, and it lays out the current goals and technologies to be used to build the project. This pipeline has four main stages: the **Development Stage**, the **Alpha Testing Stage**, the **Beta Testing Stage**, and the **General Availability Stage**. The **Continuous Feedback and Improvement** refers to technologies that will be used to collect feedback, whether automated or from users, to improve the product continuously both during and after the pipeline stages.
## Development Stage
In the Development Stage, we will be creating the code foundation for the website, including the back-end database to store user account information.
_Visual Studio Code_ will be used for the IDE, and we will be coding in the Python programming language.
We will use _GitHub_ for version control and holding our coding standards.
_GitHub Actions_ will allow us to merge code from different branches easily when working in different stages.
## Alpha Testing Stage
For alpha testing, we will use _Selenium WebDriver_ to conduct automatic testing on our website.
We will use _Jira_ to track issues from the tests; it can be integrated into _Selenium_ so that tickets are automatically created when tests fail.
## Beta Testing Stage
During our beta testing, we will use _Datadog_ to monitor the performance of our website as beta testers use it. We will also use _SurveyMonkey_ to collect feedback from the testers on any features or issues within the project.
## General Availability Stage
We plan to publicly release the project in April of 2025. We will automate the release using _GitHub Actions_. To monitor our project after the release, we will use the _Flask Monitoring Dashboard_. To give our users support, we will use _Tawk.to_, as well as have an FAQ page and a customer support email that they can send questions to.
## Continuous Feedback and Improvement
In order to collect feedback from errors automatically, we will be integrating _Sentry.io_ into _Jira_ to monitor errors from code.
To collect user feedback, we will be using _SurveyMonkey_ to create questions and store answers from users.
For A/B Testing of our website, we will be using _Mida_ to set up and collect data about the different versions of our site.