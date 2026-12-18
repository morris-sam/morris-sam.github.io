---
layout: default
---
# OM 621 - Creation of Informative Visualizations

## Executive Summary

Visuals help give numbers and figures perspective. The visuals created here focused on a need to analyze the delay between a company shipping something, and the invoice for that shipment arriving.

This is done from the perspective of a consultant outside the company that the data is coming from.

Files containing this can be found [in my OM-621 repository](https://github.com/morris-sam/OM-621).

This project was done in 3 separate assignments, building off each other to provide more information and better visuals.

Assignment 1 focused on developing the story and the goal of this project, before data is involved. Why do I need this information? Why is it important? Why should the issue at hand be something to be concerned about?

Assignment 2 focused on analyzing the data through different lenses in Python. Trends between different sites, transportation modes, divisions, regions, and even invoice amounts were analyzed for a pattern or something to explain the issue at hand. This step involved creating 22 different visuals, each one comparing whether two variables can determine trends in this delay.

![Plot Example](/assets/img/Python.png)

Assignment 3 focused on making visuals reproducible and more accessible by using PowerBI. This dashboard contains 4 sheets, analyzing different statistics and metrics related to the data.

![PowerBI Example](/assets/img/PowerBI.png)

Together, these parts navigated the process of explaining the issue, creating customized visualizations, and making filtered visualizations for different categories.

## Assignment 1: The Story

Before even looking at data, we need to understand _why_ to look at the data. Without a problem or something to aim toward, there's no incentive to change.

Assignment 1 focused on creating the background for this project, broken down into 7 parts.

**Part 1: The "Who, What, and How"**

Knowing "who" the audience is that you're going to pitch an idea to is important, as different people have different things they're looking for.

Being able to focus on "what" you want the audience to know is the point of visual analytics and the purpose of using data to make a decision.

Deciding on "how" to use the data to make a point can determine how much control you have over what your audience sees, and how many details they're provided.

_Example answer:_

Who: My boss, company logistics manager(s), supply chain director, operations director, and relevant reports.

What: Issues regarding invoice delays cause difficulties in forecasting the budget of transportation costs, and identifying their sources later on.

How: Interviews with front-line workers and data requests and cleaning. This can be presented as a live presentation with visuals showing the average time between when a shipment is shipped/received, and when the invoice for it arrives.

**Part 2: Getting to Know the Audience**

People are not all the same. They will resonate with different visual styles and amounts of data differently. Sometimes they may not even understand the issue at hand. Making sure you understand your audience, how much they know about the issue, and their preferences can change how you convey the main message.

_Example answer:_

Logistics managers have a busy job. Their job manages the flow of materials from place to place,
and making sure they do so without added costs. Although they may not be able to initially see
how this problem is an issue, I would need to find out more things about them to tailor my
presentation and make it effective.
1. How knowledgeable they are of the invoice process. If they don't understand how
   accounts payable does invoice verification and payment processing, then they'll be
   confused and see the issue as too difficult to fix.
2. Look into what they specifically do within their role. Not all logistics managers are
   the same. Some oversee the locations where the shipments are packaged and shipped
   from, some are the intermediary between the main company and a third-party company.
   Making sure there are at least two that oversee the packaging and shipping and can
   provide their inputs after the presentation would help those that aren't.
3. Issues they've encountered due to the budget being what they expected, but having to
   use it to pay off last month's invoices. This could include not being able to expand
   operations, forego machine maintenance, or other related issues.

**Part 3: Data**

To actually begin and analyze the issue, we need data. We don't want something irrelevant or unnecessary, and we don't want too little either.

_Example answer:_

Since this project is analyzing the delay between each shipment being made and its invoice being received, I would need time-series data containing the shipping and invoice dates for each shipment. This data should ideally contain relevant variables such as division, region, etc.

**Part 4: 3-Minute Story**

A good explanation of the problem and its solution should be able to be told in a 3-minute story without any visuals. It should be summarized by a main idea, which is a single sentence that conveys your point of view and describes the problem.

_Example answer:_

Within the last year, {company} has budgeted ${transportation_budget} towards its logistics and
transportation needs. While what's being budgeted for each month is being spent, it's not just
being spent on shipments for the relevant month. Shipments are being made and received on
time, and in a good condition, but our third parties aren't always charging us for doing so in a
timely manner. We've found that {invoices_after_one_month}% of invoices are received at least
a month after something is shipped, with a general average being around
{average_invoice_delay} days. This can result in as much as
{percentage_spent_for_prior_periods}% of the monthly budget already being allocated to paying
invoices long after the shipments have been received. This can cause some issues, such as the
plan three months ago to upgrade the software used in the shipping warehouse to a model that
would work better than what was being used. However, the invoice for a shipment from two
months prior came in, and used up the funds that would have started that process. The budget did
not properly account for an invoice two months after it was shipped, and plans to use it were
canceled. Late invoices are causing issues for the transportation department and its budget, and I
hope that reducing this delay can be paid more attention to.

**Part 5: Storyboard**

The best way to plan out your story and visuals, is to create another visual in a storyboard. This is an outline of the structure for your communication, planning out what you need and what order to present them in.

_Example answer:_

![Storyboard](/assets/img/Storyboard.png)

**Part 6: Information Visualizations**

Further developing on the "how", we need to figure out what type of visualizations to make and how to design them. They should be relevant as to what they're trying to convey, and avoid confusing the audience.

_Example answer:_

One the visualizations is a text display showing the average time between when a shipment is
shipped, and when the invoice for it arrives. On the same slide, I'd also probably include a
horizontal bar chart for the average for each of the third-party delivery companies, highlighting
the top three as something that would need to be examined more closely.

I'd also include a stacked column chart, showing how much the transportation budget was for a
given month, and how much of it was spent on paying for shipments in prior months. I'd also try
to compare it to transportation departments in other companies to show what a healthy area
should be, compared to what the company's is.

**Part 7: Success**

Having a goal in mind can be a driving force, so knowing what would qualify as "success" on a project gives us something to measure against.

_Example answer:_

The company should have a tool available to better estimate and forecast the impact of the delay in receiving invoices for their shipments.
