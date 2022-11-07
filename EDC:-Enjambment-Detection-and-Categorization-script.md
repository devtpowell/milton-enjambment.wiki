# Table of Contents
1. [What EDC does](What-EDC-does)
2. [Types of Categorization](Types-of-Categorization)
2.1 [Necessary Enjambment](Necessary-Enjambment)
2.2 [Adding Enjambment](Adding-Enjambment)
3. [How to Use It](How-to-Use-It)
# EDC Usage Guide
## What EDC does
EDC is a tool for detecting and categorizing the poetic device known as [enjambment](https://www.poetryfoundation.org/learn/glossary-terms/enjambment) in English language poetry using Python and the [Natural Language Toolkit](https://www.nltk.org/). It does so by determining if the shift from one line to the next contains a break in syntax via punctuation. Having isolated pairs of enjambed lines, it finds the whole syntactical unit which the enjambed line break belongs to, then determines the type of enjambment based on the set of rules outlined by Milman Perry in the essay [“The Distinctive Character of Enjambement in Homeric Verse”](www.jstor.org/stable/282817).
## Types of Categorization

### Necessary Enjambment

In this form, the line break occurs before the completion of a whole syntactical unit, i.e. between a subject and its action, such as in the following:

> The birds their notes renew, and bleating herds<br>
> Attest their joy, that hill and valley rings. (*Paradise Lost*, Book II. 494-495)

Note here that the subject "bleating herds" has been separated across the line's end from its action "Attest". This form is more difficult for a hearing party to parse and is thus more indicative of a poem which is more "literary" in style rather than oratorical.

### Adding Enjambment

In this form, the line break occurs after a complete syntactical unit and what follows simply enriches its meaning either by addition or contrast. This style flows more readily and is often seen in higher proportion in works which more closely resemble spoken poetry or song due to their relative ease for a listener to parse.

> no, let us rather choose<br>
> Armed with Hell flames and fury all at once" (*Paradise Lost*, Book II. 60-61).

## How to Use It

For now, the code is available readily in GitHub. Future versions will be in the form of a script and eventually, web app, which one can plug in whatever poetry they like.