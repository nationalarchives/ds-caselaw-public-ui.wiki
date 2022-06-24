## 1. Summary

This report has been prepared in support of the sprint task to [review judgment HTM and formatting](https://trello.com/c/BAcpOfm8). It describes the conformance of a sample judgment with [W3C’s Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/). The review process is described in Section 5 below and is based on evaluation described in [Accessibility Evaluation Resources](https://www.w3.org/WAI/eval/).

Based on this evaluation, the page does not meet WCAG 2.1, Conformance Level AA. Detailed review results are available in Section 6 below. Resources for follow-up study are listed in Section 7 below. Feedback on this evaluation is welcome.

## 2. Background about evaluation

Conformance evaluation of web accessibility requires a combination of [semi-automated evaluation tools](https://www.w3.org/WAI/ER/tools/) and manual evaluation by an experienced reviewer. The evaluation results in this report are based on evaluation conducted on the following date(s): 24 June 2020. The page may have changed since that time.

## 3. Scope of the review 

A single sample judgment was included in this review: [Advanced Bionics AG &; Anor. v Med-El Elektromedizinische Gerate GMBH](https://caselaw.nationalarchives.gov.uk/ewhc/pat/2022/1345)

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

Those images that do not have a text alternative are informative (rather than decorative) and there are many instances where the image is required to understand related text. For example:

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

**This success criterion was failed because a HTML table is used for layout in the judgment header but the content does not make sense when linearised (https://www.w3.org/WAI/WCAG21/Techniques/failures/F49)**
