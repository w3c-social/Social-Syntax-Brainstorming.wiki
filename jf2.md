# Syntax

## Reserved Keywords
The following keywords are reserved and cannot be used as property names in vocabularies.

* type
* url
* children
* content-type
* value

## Posts

### Post Objects
A post is composed of a "type" property, and one or more additional properties that describe the post.

The "type" property has a value that describes the vocabulary of this post. Common values include "entry", "card", etc. See [Microformats 2 vocabularies](http://microformats.org/wiki/microformats-2#v2_vocabularies) for the full list.

Any additional properties in the post object are considered part of the post's vocabulary.

### URL Values
Every value that is a URL is in an object with a property of url.

```json
{
  "url": "http://example.com/image/100.jpg"
}
```

This means in order to know if something is a URL, you don't need any knowledge of the vocabulary, and do not need to inspect the value to see if it looks like a URL, which simplifies consumption of the data.

Since the microformats parser knows that a value came from an img, video or audio tag, we can even specify the type of the nested object. The type of the object is either "image", "audio" or "video" depending on the HTML tag it was parsed from. The nice thing is that this requires no additional work on the part of the author of the HTML, since it is all derived from the markup they use.

```json
{
  "type": "image",
  "url": "http://example.com/image/100.jpg"
}
```

#### Multiple URLs for video/audio/picture
Since HTML video/audio/picture tags may have multiple URLs, we need a way to convey this information in the JSON representation.

```html
<div class="h-entry">
  <video class="u-video" width="640" height="360" preload controls>
    <source src="sample_h264.mov" type='video/mp4; codecs="avc1.42E01E, mp4a.40.2"' />
    <source src="sample_ogg.ogv" type='video/ogg; codecs="theora, vorbis"' />
    <source src="sample_webm.webm" type='video/webm; codecs="vp8, vorbis"' />
  </video>
</div>
```

```json
{
  "type": "entry",
  "video": [
    {
      "type": "video",
      "content-type": "video/mp4",
      "url": "sample_h264.mov"
    },
    {
      "type": "video",
      "content-type": "video/ogg",
      "url": "sample_ogg.ogg"
    },
    {
      "type": "video",
      "content-type": "video/webm",
      "url": "sample_webm.webm"
    }
  ]
}
```

### Post Properties

The list of valid post properties is defined by the vocabularies. This allows new vocabularies to be developed outside the development of the syntax.

Most values will be strings. If a property (such as `author`) references another object, the value of the property is a JSON object with a property "url" referencing the object, and may contain other properties that belong to the original object.

Values may also be arrays if the vocabulary allows for multiple values of the property.

### Example Post

```json
{
  "type": "entry",
  "published": "2015-10-20T15:49:00-0700",
  "url": "http://example.com/post/fsjeuu8372",
  "author": {
    "type": "card",
    "name": "Alice",
    "url": "http://alice.example.com",
    "photo": {
      "type": "image",
      "url": "http://alice.example.com/photo.jpg"
    }
  },
  "name": "Hello World",
  "content": "This is a blog post"
}
```

```json
{
  "type": "entry",
  "published": "2015-10-20T15:49:00-0700",
  "url": "http://example.com/like/r23eugi02c",
  "author": {
    "type": "card",
    "name": "Alice",
    "url": "http://alice.example.com",
    "photo": {
      "type": "image",
      "url": "http://alice.example.com/photo.jpg"
    }
  },
  "like-of": {
    "url": "http://bob.example.com/post/100"
  }
}
```

### Author

An author is represented by the h-card vocabulary, and consists of a name, photo URL, URL to the author profile, and [others](http://microformats.org/wiki/h-card). This is represented by the following JSON.

```json
{
  "type": "card",
  "name": "Aaron Parecki",
  "photo": {
    "type": "image",
    "url": "http://aaronparecki.com/photo.jpg"
  },
  "url": "http://aaronparecki.com/"
}
```

### HTML Content
By default, any string value is to be interpreted as literal plaintext. This means when displaying a string in an HTML page, it must be HTML escaped.

If the value of a property should be interpreted as HTML, it should be enclosed in an object noting its content type as follows.

```json
{
  "type": "entry",
  "content": {
    "content-type": "text/html",
    "value": "<b>Hello World</b>"
  }
}
```

## Collections

Posts can live inside of collections. A collection may be a home page feed, or a feed of other posts such as a list of contacts, a list of things someone has liked, etc. There is no requirement that all posts in a collection need to be of the same type.

The collection may also have its own properties such as "name" or "author". 

```json
{
  "type": "feed",
  "url": "http://alice.example.com/collectionurl",
  "name": "Alice's Home Page",
  "author": {
    "type": "card",
    "name": "Alice",
    "url": "http://alice.example.com",
    "photo": {
      "type": "image",
      "url": "http://alice.example.com/photo"
    }
  },
  "children": [
    { ... },
    { ... }
  ]
}
```

### Multiple items on a page
If an HTML page contains multiple top-level items, (most commonly found when a page contains a list of h-entrys), the parser creates an implicit top-level collection with no properties.

```json
{
  "children": [
    { ... },
    { ... }
  ]
}
```

## Alternative

Using `@type` and `@id` instead of `type` and `url` lets people use JSON-LD if they want, but can ignore it otherwise. This is how the [annotations group](http://www.w3.org/TR/annotation-model/#annotations) has written their spec.

```json
{
  "@type": "entry",
  "@id": "http://example.com/post/fsjeuu8372",
  "published": "2015-10-20T15:49:00-0700",
  "author": {
    "@type": "card",
    "@id": "http://alice.example.com",
    "name": "Alice",
    "photo": {
      "@type": "image",
      "@id": "http://alice.example.com/photo.jpg"
    }
  },
  "name": "Hello World",
  "content": "This is a blog post"
}
```

## Deriving the Syntax

This syntax is derived from HTML with Microformats2, converted to JSON, converted to a simplified JSON. The examples below illustrate the process.

## Note

### HTML + Microformats
```html
<article class="h-entry">
  <h1 class="p-name">Hello World</h1>
  <p>Published by <a class="p-author h-card" href="http://example.com/">A. Developer</a>
     on <a href="http://example.com/2015/10/21" class="u-url"><time class="dt-published" datetime="2015-10-21T12:00:00-0700">October 21<sup>st</sup>, 2015</time></a>
 
  <p class="p-summary">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus imperdiet ultrices pulvinar.</p>
 
  <div class="e-content"><p>Donec dapibus enim lacus, <i>a vehicula magna bibendum non</i>. Phasellus id lacinia felis, vitae pellentesque enim. Sed at quam dui. Suspendisse accumsan, est id pulvinar consequat, urna ex tincidunt enim, nec sodales lectus nulla et augue. Cras venenatis vehicula molestie. Donec sagittis elit orci, sit amet egestas ex pharetra in.</p></div>
</article>
```

### Parsed Microformats JSON

```json
{
  "items": [
    {
      "type": [
        "h-entry"
      ],
      "properties": {
        "author": [
          {
            "type": [
              "h-card"
            ],
            "properties": {
              "name": [
                "A. Developer"
              ],
              "url": [
                "http:\/\/example.com\/"
              ]
            },
            "value": "A. Developer"
          }
        ],
        "name": [
          "Hello World"
        ],
        "summary": [
          "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus imperdiet ultrices pulvinar."
        ],
        "url": [
          "http:\/\/example.com\/2015\/10\/21"
        ],
        "published": [
          "2015-10-21T12:00:00-0700"
        ],
        "content": [
          {
            "html": "<p>Donec dapibus enim lacus, <i>a vehicula magna bibendum non<\/i>. Phasellus id lacinia felis, vitae pellentesque enim. Sed at quam dui. Suspendisse accumsan, est id pulvinar consequat, urna ex tincidunt enim, nec sodales lectus nulla et augue. Cras venenatis vehicula molestie. Donec sagittis elit orci, sit amet egestas ex pharetra in.<\/p>",
            "value": "Donec dapibus enim lacus, a vehicula magna bibendum non. Phasellus id lacinia felis, vitae pellentesque enim. Sed at quam dui. Suspendisse accumsan, est id pulvinar consequat, urna ex tincidunt enim, nec sodales lectus nulla et augue. Cras venenatis vehicula molestie. Donec sagittis elit orci, sit amet egestas ex pharetra in."
          }
        ]
      }
    }
  ]
}
```

### Simplified JSON

```json
{
  "type": "entry",
  "author": {
    "type": "card",
    "url": "http://example.com",
    "name": "A. Developer"
  },
  "url": "http://example.com/2015/10/21",
  "published": "2015-10-21T12:00:00-0700",
  "name": "Hello World",
  "summary": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus imperdiet ultrices pulvinar.",
  "content": "Donec dapibus enim lacus, a vehicula magna bibendum non. Phasellus id lacinia felis, vitae pellentesque enim. Sed at quam dui. Suspendisse accumsan, est id pulvinar consequat, urna ex tincidunt enim, nec sodales lectus nulla et augue. Cras venenatis vehicula molestie. Donec sagittis elit orci, sit amet egestas ex pharetra in."
}
```

## Context

A more updated version at https://github.com/dissolve/socialstream/blob/master/jf2.php
currently hosted at http://stream.thatmustbe.us/jf2.php

```json
{
  "@context": {
    "mf": "http://microformats.org/wiki/",
    "url": "@id",
    "type": "@type",
    "lang": "@language",
    "value": "@value",


    "adr": "mf:h-adr",
    "card": "mf:h-card",
    "entry": "mf:h-entry",
    "event": "mf:h-event",
    "feed": "mf:h-feed",
    "geo": "mf:h-geo",
    "item": "mf:h-item",
    "listing": "mf:h-listing",
    "product": "mf:h-product",
    "recipe": "mf:h-recipe",
    "resume": "mf:h-resume",
    "review": "mf:h-review",
    "review-aggregate": "mf:h-review-aggregate",


    "additional-name": "mf:microformats2#p-additional-name",
    "adr": "mf:microformats2#p-adr",
    "affiliation": "mf:microformats2#p-affiliation",
    "altitude": "mf:microformats2#p-altitude",
    "anniversary": "mf:microformats2#dt-anniversary",
    "audio": "mf:microformats2#u-audio",
    "author": "mf:microformats2#p-author",
    "author": "mf:microformats2#p-author",
    "bday": "mf:microformats2#dt-bday",
    "best": "mf:microformats2#p-best",
    "brand": "mf:microformats2#p-brand",
    "category": "mf:microformats2#p-category",
    "contact": "mf:microformats2#p-contact",
    "content": "mf:microformats2#e-content",
    "count": "mf:microformats2#p-count",
    "country-name": "mf:microformats2#p-country-name",
    "description": "mf:microformats2#p-description",
    "duration": "mf:microformats2#dt-duration",
    "education": "mf:microformats2#p-education",
    "email": "mf:microformats2#u-email",
    "end": "mf:microformats2#dt-end",
    "experience": "mf:microformats2#p-experience",
    "extended-address": "mf:microformats2#p-extended-address",
    "family-name": "mf:microformats2#p-family-name",
    "gender-identity": "mf:microformats2#p-gender-identity",
    "geo": "mf:microformats2#p-geo",
    "given-name": "mf:microformats2#p-given-name",
    "honorific-prefix": "mf:microformats2#p-honorific-prefix",
    "honorific-suffix": "mf:microformats2#p-honorific-suffix",
    "identifier": "mf:microformats2#u-identifier",
    "impp": "mf:microformats2#u-impp",
    "in-reply-to": "mf:microformats2#u-in-reply-to",
    "ingredient": "mf:microformats2#p-ingredient",
    "instructions": "mf:microformats2#e-instructions",
    "item": "mf:microformats2#p-item",
    "job-title": "mf:microformats2#p-job-title",
    "key": "mf:microformats2#u-key",
    "label": "mf:microformats2#p-label",
    "latitude": "mf:microformats2#p-latitude",
    "locality": "mf:microformats2#p-locality",
    "location": "mf:microformats2#p-location",
    "logo": "mf:microformats2#u-logo",
    "longitude": "mf:microformats2#p-longitude",
    "name": "mf:microformats2#p-name",
    "nickname": "mf:microformats2#p-nickname",
    "note": "mf:microformats2#p-note",
    "nutrition": "mf:microformats2#p-nutrition",
    "org": "mf:microformats2#p-org",
    "organization-name": "mf:microformats2#p-organization-name",
    "organization-unit": "mf:microformats2#p-organization-unit",
    "photo": "mf:microformats2#u-photo",
    "post-office-box": "mf:microformats2#p-post-office-box",
    "postal-code": "mf:microformats2#p-postal-code",
    "price": "mf:microformats2#p-price",
    "published": "mf:microformats2#dt-published",
    "rating": "mf:microformats2#p-rating",
    "region": "mf:microformats2#p-region",
    "rev": "mf:microformats2#dt-rev",
    "review": "mf:microformats2#p-review",
    "reviewed": "mf:microformats2#dt-reviewed",
    "reviewer": "mf:microformats2#p-reviewer",
    "role": "mf:microformats2#p-role",
    "sex": "mf:microformats2#p-sex",
    "skill": "mf:microformats2#p-skill",
    "sort-string": "mf:microformats2#p-sort-string",
    "start": "mf:microformats2#dt-start",
    "street-address": "mf:microformats2#p-street-address",
    "summary": "mf:microformats2#p-summary",
    "tel": "mf:microformats2#p-tel",
    "tz": "mf:microformats2#p-tz",
    "uid": "mf:microformats2#u-uid",
    "updated": "mf:microformats2#dt-updated",
    "video": "mf:microformats2#u-video",
    "votes": "mf:microformats2#p-votes",
    "worst": "mf:microformats2#p-worst",
    "yield": "mf:microformats2#p-yield",


    "dtend": "end",
    "dtstart": "start",
    "entry-title": "name",
    "fn": "name"
  }
}

```