## Introduction

An annotation is considered to be a set of connected resources, typically including a body and target, and conveys that the body is related to the target. The exact nature of this relationship changes according to the intention of the annotation, but the body is most frequently somehow "about" the target.

## Example

    {
      "@id": "http://example.org/anno1",
      "@type": "Annotation",
      "body": {"@id": "http://example.org/post1"},
      "target": "http://example.com/page1" 
    }

## Creating Web Annotations

Annotations provide a more powerful way for an active Reader to comment, correct, highlight, or categorize content selections. With annotations, a reader can target a discrete selection. A selection can be text, a section of an image, a location on an interactive map, a timestamp of a video or audio, or a data representation that has an underlying data source. A reader can even annotate a footnote or a traditional site comment. Other readers can annotate sections of content that overlap existing annotations and even annotate annotations themselves, in threaded replies.

## Distributed publication of Web Annotations

When a reader creates a Web annotation, they don't have to publish it on the original content site; the reader can publish their annotation content on one or more third-party “annotation services”, or on the reader's local device. This decentralization is one of the key features of Web Annotations, giving the reader (who is now a Content Creator) their choice of publishers, reader communities, and publishing policies. This helps promote healthy competition between services and discourages publisher lock-in. Individuals or special-interest communities can even host their own annotation services.

For further information, see https://www.w3.org/annotation/