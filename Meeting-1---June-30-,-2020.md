# pyDARN Developers Meeting

**Release in progress**: pyDARN v 1.1

## Members That Attended 
Kevin Krieger

Marina Schmidt

Carley Martin

Cooper Roberston

Daniel Billett 

Emma Bland

Kevin Sterne

Katie Herlingshaw

Keith Kotyk

Kevin Sterne

Marci Detwiller

Angeline Burrell 

## Agenda Points

### 1. pyDARN Joining Data Analysis Working Group (DAWG)
Reasons for joining DAWG:
- Longevity 
- Assurance of scope is maintained

Conditions: 
- Don't need to work on RST if you don't want to 
- DAWG members are also not asked to work on pyDARN

#### Discussion

EB: Joining would help make cross-software decisions if communication is more formal under the umbrella of DAWG.

KS: Rationale for this - it’s a compliment to the C/IDL plotting code that exists in RST already, so this complements that since python is a 
popular language. Thanks for the great efforts

MS: Help with standardizing for plotting. Will always try to provide agenda so that you don’t need to stay for RST related things if you don’t want to during meetings.

EB: PI's have accepted pyDARN into the DAWG but the charter including pyDARN has not been accepted. 

### 2. Meeting Notes:

Where should the meeting notes be placed?

#### Conversation

AB: Following RST lead is good idea, but would also be simple to use the wiki, so both are good ideas.

EB: Behind the website is the github repo, have been keeping private meeting minutes there, just for WG access. Can use that instead of wiki 
if you like.

MS: Any reason for keeping them private?

EB: Yes, WIP stuff shouldn’t be relied on or misinterpreted in the future.

MS: pydarn not at that point yet. Still OK with putting them on wiki, public, on DAWG website or github. Any concerns?
Nobody: *crickets*

#### Conclusion

- [X] **pyDARN meetings will be placed on the wiki page and DAWG github**

### 3. Citing pydarn

Using zenodo to DOI software. Does anyone have any issues with the method for authorship?

#### Conversation 
No response

MS: Also doing zenodo pull request (#60) please take a look and make sure things are spelled correctly. If you have a common last name try to add in your middle initial. To make sure you get properly cited.

---
MS: Attended the CEDAR workshop last week. Also had a discussion later on about how to cite software and a reminder to them to cite software. DOI in the plot wasn’t popular, the logo in the plot was suggested. Adding DOI information as a warning when people plot, to the terminal output.

AB: I like the terminal output option.

KH: Me too

EB: Me three

KKotyk:  Could also put help page for pydarn into the terminal output

#### Conclusion

- [ ] **Authorship of 2-3 main developers will stay at the top of the list and other members will follow** 
- [ ] **If members go stale in helping with pyDARN releases they may be removed from the list** 
- [ ] **Terminal output and help page for citing pyDARN** 

### 4. IO in pydarn

Should the IO package separate from pyDARN?

If so thoughts on the pyDARN package name? 

#### Conversation

KKotyk: 100% separate, very useful to me.

AB: I agree

KKrieger: Agree

MD: Agree

KKotyk: Pydarn does a lot of stuff that may not be necessary for certain users

MS: I think IO and file checking should still be together

AB: Plotting should definitely be separate, heavier install.

MS: OK let’s go forward with that, send email if you want to discuss further. Will put deprecation warning for next release and taken out after. 

---

MS: What name should we make IO portion?

AB: pydarn-io (some others I missed, sorry AB)

EB: pyDARNio

KS: At some point we talked about similar thing, keep basics as Davitpy, anything on top was called davitpy-tools

MS: Would like to keep pydarn as what it is

KS: From experience, that’s common for software packages (packagename-dev packagename-tools, etc… to indicate this is extra).

MS: If anyone has suggestion for names, put in the chat or send email. Will need own release. Will move with pyDARNio for now.

#### Conclusion

- [ ] **pyDARN IO package will be separated in v 1.2** 
- [X] **pyDARN deprecation warnings will be in v 1.1**
- [X] **pyDARNio will be the new package name for pyDARN's IO package**

### 5. Release 1.1
Do we want to include fan plots in the next release? 

#### Conversation: 

MS: Graciously received fan plots from Dan, thanks Dan. Wondering if you want to talk about status of fanplots? Should it go into 1.2 or hold off?

DB: They work, but leaning towards leave it out right now, there are certain scans that cause things to break still. Rough edges still need 
to be worked out, don’t think it’s quite ready yet. Probably better to pull out (scan?) and make it it’s own thing. Works great if you have the standard operating mode but [need to take care of edge cases]

AB: Agree, did test today and came across unrelated error submitted issue for. Would be good to streamline more things and pull in fanplot PR.

MS: Sounds good. If anyone thinks it should go in 1.2 let me know. Trying to get test release out this Friday or Monday given the two North American holidays.

#### Conclusion
- [ ] **pyDARN fan plots will be in v 1.2 release**

### 6. Development process
What is the development process on pyDARN? 

#### Conversation
MS: If you want to work in pydarn, create a project in pydarn *shows projects tab on github*. You’re welcome to add on to a project or create your own. It helps for working in a team collaboratively. Can see what others on and contribute where you can. Write code, create PR. 
** note that you can create branches on top of branches if things can stand alone **

MS: You’re welcome to create issues as well. I have created templates for pull requests and for issues. Angeline, is the PR #48 ready to merge?

AB: Yes

MS: Needs code review, testing then merge. If you’re the last to review and tests pass then you can ask and merge, then you can delete the branch, no problem. It’s always possible to go back, since we’re using git. *merges her own PR and deletes branch, shows the ‘restore branch’ button*

MS: As a refresher, if you are going to code-review I encourage anyone to do it, you don’t need to be an expert. *shows how to add code review comment, and how to add suggestion* [these make it quick to make very quick obvious changes to the PR, since the person looking at review can just accept the suggestion].

MS: Also working on developer guidelines. Will also be putting out two presentations that were done at CEDAR.

### Conclusion 
- [ ] **If code is tested, reviewed then merge and delete branch**
- [ ] **MS will work on developer guidelines**

#### 7. Future direction
Does anyone have top priority data visuals? 

### Conversation 

EB: Votes for convection maps.

KKrieger: Maybe stuff that Cooper has been working on

CR: Have been plotting lag-0 pwr, other stuff for noise detection.

MS: pydarn not just for scientists, could support engineering diagnosis plotting as well

KH: Would like fan plots, would like to be able to zoom in on fan plot, which would be helpful for my project.

MS: Cool, maybe not current PR for fan plots but possibly a future version

DB: Could be doable, just decrease coordinates

AB: Plot in ( local?) instead of (mlt?)

DB: Could do it manually if decent enough at python, just plot as lon-lat square

KH: Could figure out, but in the future would be nice for automatic creation

MS: Question to scientists: Do you use the geographic layout on plots? Do you like it?

AB: I like it

MS: Was looking into a different type of layout

AB: Unfortunate about basemap and cartopy. Second one alive but not very good. Basemap officially deprecated but I think it works better.

KSterne: Someone at VT using, having issue with AACGM

MS: Anyone have a suggestion for other python geo-layout tools? There’s also another student at ICEBEAR that uses it. 

MS: Next steps, get Cooper to put in noise plots, deprecate IO package

MS: How do people feel about slant ranges? 

AB: Used in my most recent publication. Some people prefer one thing over another, will be slightly different in different papers, slant range is slightly more accessible.

#### Conculsion

- [ ] Zooming ability on fan plots
- [ ] convection maps 
- [ ] geographical background 
- [ ] slant ranges 
- [ ] frequency plots for noise-analysis

### 8. Other Business

AB: Should we settle on a time to talk about the IO package?

MS: Once we release the test branch for pydarn 1.1, and create a repo for pydarn IO. then can send out a doodle poll.

MS: Any ?s, feedback, or suggestions, email me directly. 

### Conclusion 

- [ ] **email for a pyDARNio dev meeting after pyDARN v 1.1 release 


**Thanks everyone**
