# Target audience
 AI Admins who need to analyze applications which uses ColdFusion


# Description

This extension provides support (object, links and technical size and quality rules) for analyzing ColdFusion application

## In what situation should you install this plug-in?

The basic idea is that Cast should be able to analyze a ColdFusion application, and provide a framework to deliver maintainability and quality indexes.

# CAST AIP compatibility

This profile:

# CAST AIP release
	
Supported
7.3.x	(coche)

## Quality Rules	

*     CSS

*     ORA (missing)

*     TSQL (missing)

SGBD | test | test
:-- | :--: | --:
test | test  | test
test| test | test
test| test  | test

#  Prerequisites
	An installation of any compatible release of CAST AIP (see table above)

# Installation instructions

Please refer to the CAST Standard documentation for installation instructions for AIP Extensions - use the Extension Downloader for that purpose

# Packaging, delivering and analyzing your source code

No specific steps involved in handling ColdFusion files for analysis.


# What results can you expect?

Once the analysis/snapshot generation has completed, you can view the results in the normal manner. The following objects, links will be displayed in CAST Enlighten - the list of Quality rules is also provide if applicable

## Objects
Icon	Description
[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-12 17:37:11.png] 	ColdFusion Component
[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-12 17:37:59.png] 	ColdFusion Form
[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-12 17:45:42.png] 	

ColdFusion Function
[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-12 17:46:25.png] 	ColdFusion IF statement
[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-12 17:45:42.png] 	ColdFusion Query
[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-12 17:46:52.png] 	ColdFusion Script
[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-12 17:45:42.png] 	ColdFusion Stored Procedure
[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-12 17:44:46.png] 	ColdFusion Template
[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-12 17:45:15.png] 	ColdFusion Transaction
[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-12 17:45:42.png] 	JFunction

	ColdFusion Execute

	ColdFusion MailSend

	ColdFusion Fuse Action


## Links
Source	Link type	Target	Example
ColdFusion Function	BelongsTo Link	
	[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-14 17:45:56.png]
ColdFusion IF statement	BelongsTo Link	
	[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-14 17:47:34.png]

	
	
	[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-14 17:49:16.png]
ColdFusion Template to ColdFusion Function	
	
	[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-14 17:51:18.png]
ColdFusion Function to ColdFusion Query	
	
	[SDL - Global Solution Delivery Portal > ColdFusion Extension description > image2015-10-14 17:53:27.png]
##  Quality Rules

###	61013: Architecture - Object-level Dependencies
* 2351120	ColdFusion: Avoid Functions with a high Fan-out
* 2351122	ColdFusion: Avoid Functions with a high Fan-in
* 2351124	ColdFusion: Avoid Scripts with a high Fan-out
* 2351126	ColdFusion: Avoid Scripts with a high Fan-in
* 2351128	ColdFusion: Avoid Templates with a high Fan-out
* 2351130	ColdFusion: Avoid Templates with a high Fan-in


###	66009: Architecture - Reuse
* 2351160	ColdFusion: Avoid too many copy pasted artifacts


###	61009: Complexity - Algorithmic and Control Structure Complexity
* 2351180	ColdFusion: Avoid Functions with high Cyclomatic Complexity
* 2351182	ColdFusion: Avoid Scripts with high Cyclomatic Complexity
* 2351184	ColdFusion: Avoid Templates with high Cyclomatic Complexity


###	61011: Complexity - SQL Queries
* 2351280	ColdFusion: Avoid  Queries with a Complex SELECT Clause


###	61027: Dead code (static)
* 2351320	ColdFusion: Avoid unreferenced Scripts
* 2351322	ColdFusion: Avoid unreferenced Functions
* 2351324	ColdFusion: Avoid unreferenced Templates


###	61017: Documentation - Naming Convention Conformity
* 2351380	ColdFusion: Naming convention on Script
* 2351382	ColdFusion: Naming convention on Function
* 2351384	ColdFusion: Naming convention on Query
* 2351386	ColdFusion: Naming convention on Template
* 2351388	ColdFusion: Naming convention on Form


###	61006: Documentation - Style Conformity
* 2351420	ColdFusion: Avoid code lines longer than 80 characters in Functions
* 2351422	ColdFusion: Avoid code lines longer than 80 characters in Scripts
* 2351424	ColdFusion: Avoid code lines longer than 80 characters in Templates


###	61028: Documentation - Volume of Comments
* 2351440	ColdFusion: Avoid undocumented Functions
* 2351442	ColdFusion: Avoid Functions with a low comment/code ratio
* 2351444	ColdFusion: Avoid undocumented Scripts
* 2351446	ColdFusion: Avoid Scripts with a low comment/code ratio
* 2351448	ColdFusion: Avoid undocumented Templates
* 2351450	ColdFusion: Avoid Templates with a low comment/code ratio


###	66068: Efficiency - Expensive Calls in Loops
* 2351460	ColdFusion: Avoid using SQL queries inside a loop
* 2351462	ColdFusion: Avoid instanciation in loop


###	61018: Efficiency - Memory, Network and Disk Space Management
* 2351480	ColdFusion: Always Use Application.cfm and OnRequestEnd.cfm
* 2351482	ColdFusion: Avoid using cffile for file access
* 2351484	ColdFusion: Avoid using cfdump without IsDebugMode
* 2351486	ColdFusion: Avoid using inline-IF (IIF)


###	61019: Efficiency - SQL and Data Handling Performance
* 2351540	ColdFusion: Avoid Queries with COUNT(*) statement
* 2351542	ColdFusion: Avoid Queries using JOINS  on more than 4 Tables
* 2351544	ColdFusion: Avoid Queries using GROUP BY
* 2351546	ColdFusion: Avoid Queries with SELECT * statement
* 2351548	ColdFusion: Avoid Queries with Subqueries
* 2351550	ColdFusion: Avoid Queries using NOT EXISTS
* 2351552	ColdFusion: Prefer UNION ALL to UNION
* 2351554	ColdFusion: Avoid  Queries using NOT IN


###	61024: Programming Practices - Structuredness
* 2351720	ColdFusion: Avoid Break in loops


###	66069: Programming Practices - Unexpected Behavior
* 2351760	ColdFusion: Avoid missing cfdefaultcase in cfswitch construct


###	61022: Volume - Number of Components
* 2351860	ColdFusion: Avoid Templates with more than X Functions
* 2351862	ColdFusion: Avoid Templates with more than X Scripts


###	61023: Volume - Number of LOC
* 2351880	ColdFusion: Avoid Functions with more then XX Lines of Code
* 2351882	ColdFusion: Avoid Scripts with more then XX Lines of Code
* 2351884	ColdFusion: Avoid Templates with more then XX Lines of Code


# Known Limitations

<<TO ADD>>

# Analysis strategy

ColdFusion Analysis Configurations


# Extension versioning


Version
	
Date
	
Key notes

	
	

	
	



