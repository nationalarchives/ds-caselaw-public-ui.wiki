## 1. Summary

This report has been prepared in support of the sprint task to [review judgment HTM and formatting](https://trello.com/c/BAcpOfm8). It describes the conformance of a sample judgment with [W3C’s Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/).

The review process is described in Section 5 below and is based on evaluation described in [Accessibility Evaluation Resources](https://www.w3.org/WAI/eval/).

Based on this evaluation, the page does not meet WCAG 2.1, Conformance Level AA. Detailed review results are available in Section 6 below. Resources for follow-up study are listed in Section 7 below. Feedback on this evaluation is welcome.

## 2. Background about evaluation

Conformance evaluation of web accessibility requires a combination of [semi-automated evaluation tools](https://www.w3.org/WAI/ER/tools/) and manual evaluation by an experienced reviewer. The evaluation results in this report are based on evaluation conducted on the following date(s): 24 June 2020. The page may have changed since that time.

## 3. Scope of the review 

A single sample judgment was included in this review: [Advanced Bionics AG &; Anor. v Med-El Elektromedizinische Gerate GMBH](https://caselaw.nationalarchives.gov.uk/ewhc/pat/2022/1345). This judgment was provided by the Editorial Team as representing one of the more structurally complex examples. 

This is a basic evaluation against the 50 WCAG 2.1 AA Success Criteria using a single web browser (Safari 14.0.3) and VoiceOver. A fuller evaluation against the web browsers and assistive technologies specified in the service manual is necessary.

## 4. Reviewer

The review was conducted by Gwyn Jones, Lead Frontend Developer, using the [WCAG-EM report tool](https://www.w3.org/WAI/eval/report-tool/) and based on the Web Content Accessibility Guidelines Evaluation Methodology.

## 5. Results and recommended actions

The page was reviewed against all 50 WCAG 2.1 A and AA Success Criteria:

* 19 Passed
* 7 Failed
* 0 Cannot tell
* 24 Not present
* 0 Not checked

### All results

#### 1.1.1 Non-Text Content 

W3C [describe the intent of 1.1.1](https://www.w3.org/TR/UNDERSTANDING-WCAG20/text-equiv-all.html) as:

> The intent of this Success Criterion is to make information conveyed by non-text content accessible through the use of a text alternative. Text alternatives are a primary way for making information accessible because they can be rendered through any sensory modality (for example, visual, auditory or tactile) to match the needs of the user. Providing text alternatives allows the information to be rendered in a variety of ways by a variety of user agents. For example, a person who cannot see a picture can have the text alternative read aloud using synthesized speech.

**This Success Criterion was failed because 38 of the images included in the page do not have a text alternative.**

Those images that do not have a text alternative are informative (rather than decorative) and there are many instances where the image might be required to understand related text. For example:

> "The diagram below shows these cylinder magnets in the housing and the different axis of rotation." 

> "All such magnets are fitted into their respective headpiece in the same orientation illustrated in the [below] diagrams, and the magnetic dipole of the external magnet is orientated diametrically."

#### 1.2.1: Audio-only and Video-only (Prerecorded)	
Not present

#### 1.2.2: Captions (Prerecorded)	
Not present

#### Audio Description or Media Alternative (Prerecorded)	
Not present

#### 1.2.4: Captions (Live)	
Not present

#### 1.2.5: Audio Description (Prerecorded)	
Not present

#### 1.3.1: Info and Relationships 

W3C [describe the intent of 1.3.1 as](https://www.w3.org/WAI/WCAG21/Understanding/info-and-relationships.html)

> The intent of this Success Criterion is to ensure that information and relationships that are implied by visual or auditory formatting are preserved when the presentation format changes. For example, the presentation format changes when the content is read by a screen reader or when a user style sheet is substituted for the style sheet provided by the author. 
> Sighted users perceive structure and relationships through various visual cues — headings are often in a larger, bold font separated from paragraphs by blank lines; list items are preceded by a bullet and perhaps indented; paragraphs are separated by a blank line; items that share a common characteristic are organized into tabular rows and columns; form fields may be positioned as groups that share text labels; a different background color may be used to indicate that several items are related to each other; words that have special status are indicated by changing the font family and /or bolding, italicizing, or underlining them; items that share a common characteristic are organized into a table where the relationship of cells sharing the same row or column and the relationship of each cell to its row and/or column header are necessary for understanding; and so on. Having these structures and these relationships programmatically determined or available in text ensures that information important for comprehension will be perceivable to all.

**This Success Criterion was failed for multiple reasons**. These include: 

* using changes in text presentation (including bold, underline and italic) to convey information without using the appropriate markup or text (https://www.w3.org/WAI/WCAG21/Techniques/failures/F2)
* using structural markup (such as paragraphs styled to look like headings, lists and quotes) in a way that does not represent relationships in the content (https://www.w3.org/WAI/WCAG21/Techniques/failures/F43)
* not correctly marking up table headers by including headers in table data cells (https://www.w3.org/WAI/WCAG21/Techniques/failures/F91).

#### 1.3.2 Meaningful sequence
 
W3C [describe the intent of 1.3.1 as](https://www.w3.org/TR/UNDERSTANDING-WCAG20/content-structure-separation-sequence.html):

> The intent of this Success Criterion is to enable a user agent to provide an alternative presentation of content while preserving the reading order needed to understand the meaning. It is important that it be possible to programmatically determine at least one sequence of the content that makes sense. Content that does not meet this Success Criterion may confuse or disorient users when assistive technology reads the content in the wrong order, or when alternate style sheets or other formatting changes are applied.

**This success criterion was failed because a HTML table is used for layout in the judgment header but the content does not make sense when linearised because the order of items is switched (https://www.w3.org/WAI/WCAG21/Techniques/failures/F49)**

#### 1.3.3 Sensory Characteristics
Passed

#### 1.3.4 Orientation
Passed

#### 1.3.5 Identify Input Purpose
Not present

#### 1.4.1 Use of colour

W3C [describe the intent of 1.4.1 as](https://www.w3.org/WAI/WCAG21/Understanding/use-of-color.html):

> The intent of this Success Criterion is to ensure that all sighted users can access information that is conveyed by color differences, that is, by the use of color where each color has a meaning assigned to it. If the information is conveyed through color differences in an image (or other non-text format), the color may not be seen by users with color deficiencies. In this case, providing the information conveyed with color through another visual means ensures users who cannot see color can still perceive the information.

**This Success Criterion was failed because multiple diagrams use colour as the only visual means of conveying information.**

#### 1.4.2 Audio Control
Not present

#### 1.4.3 Contrast (Minimum)
Passed

#### 1.4.4 Resize text
Passed

#### 1.4.5 Images of text
W3C [describe the intent of 1.4.5](https://www.w3.org/WAI/WCAG21/Understanding/images-of-text) as:

> The intent of this Success Criterion is to encourage authors, who are using technologies which are capable of achieving their desired default visual presentation, to enable people who require a particular visual presentation of text to be able to adjust the text presentation as needed. This includes people who require the text in a particular font size, foreground and background color, font family, line spacing or alignment.

**This Success Criterion was failed because there are multiple examples where text has been embedded in images**

#### 1.4.10 Reflow
W3C [describe the intent of 1.4.10](https://www.w3.org/WAI/WCAG21/Understanding/reflow.html) as

> The intent of this Success Criterion is to support people with low vision who need to enlarge text and read it in a single column. When the browser zoom is used to scale content to 400%, it reflows - i.e., it is presented in one column so that scrolling in more than one direction is not necessary. For people with low vision, enlarged text with reflow enables reading. It is critical. Enlargement enables perception of characters. Reflow enables tracking. Tracking is following along lines of text, including getting from the end of one line to the beginning of the next line.

**This Success Criterion was failed because scrolling in multiple directions is necessary**

#### 1.4.11 Non-text contrast

W3C [describe the intent of 1.4.11](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html) as: 

> The intent of this Success Criterion is to ensure that active user interface components (i.e., controls) and meaningful graphics are distinguishable by people with moderately low vision.

**This Success Criterion was failed because multiple diagrams within the judgment do not achieve a 3:1 contrast ratio**

#### 1.4.12 Text spacing 
Passed

#### 1.4.13 Content on hover or focus
Not present

#### 2.1.1 Keyboard
Passed

#### 2.1.2 No keyboard trap
Passed

#### 2.1.4 Character keyboard shortcuts
Not present

#### 2.2.1 Timing adjustable
Not present

#### Pause, stop, hide
Not present

#### Three flashes or below threshold
Not present

#### 2.4.1 Bypass blocks
Passed

#### 2.4.2 Page titled
Passed

#### 2.4.3 Focus order 
Passed

#### 2.4.4 Link purpose (In context)
Passed

#### 2.4.5 Multiple ways
Not present

#### 2.4.6 Headings and labels
Passed. It is worth noting that the only headings on the page are in the footer. Other than these headings there is no heading structure to the page. 

#### 2.4.7 Focus visible
Passed 

#### 2.5.1 Pointer gestures
Not present

#### 2.5.2 Pointer cancellation
Not present

#### 2.5.3 Label in name
Not present

#### 2.5.4 Motion actuation
Not present

#### 3.1.1 Language of page 
Passed

#### 3.1.2 Language of parts
Not present