A key aspect of WPLib is a set of coding conventions designed to make coding more repeatable and to reduce the chance of implemented a less-than-ideal architecture.  Thus the following is a list of the code smells we have documented:

## Untraceable HTML or CSS in Theme Templates 

**Code Smell:** 

    $story->the_html();

One of the most important principles when using WPLib is that all theme templates should be traceable by a front-end developer who does not know nor understand PHP well, and definitely not PHP class structures. Thus method calls should never generate HTML unless it is standard HTML, or unless its parameter is the name of a theme _"partial"_.  

Obviously the following is a method call but it names the partial so the themer can track it down:

    $story->the_template( 'story-card' );

## Multi-dimensional Arrays used for $args
The `$args` array pattern for optional parameters is one of the most powerful for creating API interfaces that programmers are not likely going to want to refactor and thus are one of the powerful tools for creating robust and reliable architectures.  

However, `$args` only really work well when then are maintained as one (1) dimensional arrays because doing so allows defaults to be merged _generically_ in at any level of function calling stack using `wp_parse_args()`.  Thus the following is a code smell:

    function default_card_args(){
        return array(
            'meta' => array(
                'thumbnail',
                'category'
            ),
            'image_size' => 'wabe-horizontal-medium',
            'image_link' => 'post',
        );
    }

A less smelly version might look like this _(although this example, pulled from live code, has a `meta` property that is really had to understand, and thus is also a code smell):_

    function default_card_args(){
        return array(
            'meta'       => 'thumbnail,category'
            'image_size' => 'wabe-horizontal-medium',
            'image_link' => 'post',
        );
    }


## Class Constants with More than Two (2) Segments

`WPLib_Person::POST_TYPE` has two segments. `WPLib_Person::HEADSHOT_CROP_META_KEY` has four. This 2nd example indications that headshots are probably distinct from people and they should be handled separately.  This example also indicates that crops are distinct from headshot and they _also_ should be handled separately. 

## Calling WordPress API Functions in Theme Template Files
WPLib is designed to make WordPress development more robust, and it cannot help you if you fall back into using the WordPress API rather than moving calls to the WordPress API into Models and Views. So here is a code smell:


    if ($story_id = $slide->story_id() ) {
        echo get_post_permalink( $story_id );
    }

And here is the WPLib way _(where the logic is handled in the Model and/or View):_

    $slide->the_story_permalink();

Bottom line, if you calling WordPress API functions in theme template tiles, you are probably doing it wrong.

## Using a Suffix that is Not Well-Known
An example would be `WPLib::get_trending_story_arrays()`; what is an `arrays()`?  How can we be clear by looking at code what that would mean?

> Need list of well-known suffixes.

## Using a Well-Known Suffix in a Non-standard Manner
Example TBD

## Use the Right Number of Words for Identifiers
It is important to be clear and explicit so use enough to be clear, but using more words in identifiers just adds to complexity. For example:

Code Smell / Use Instead|Because
---|-----------
**Code Smell:**<ul><li>`WPLib::latest_from_syndication_stories()`</li></ul>**Use Instead:**<ul><li>`WPLib::latest_syndication_stories()`</li></ul>`|`_from` adds no value
**Code Smell:**<ul><li>`$story->primary_audio_url()`</li></ul>**Use Instead:**<ul><li>`$story->audio_url()`</li></ul>|`primary` is assumed. Using it also means someone will need to learn `primary_audio_url()` vs. being able to just guess `audio_url()`.  

## Escaping/Sanitizing in Model methods instead of View Methods

The following is uses `esc_url()` where it should not. Doing so disallows being about to access the raw value.

    function audio_url(){
        $url = null;
        if( $this->has_post() ){
            $url = get_post_meta( $this->ID(), 'wplib_audio_url', true);
            $url = esc_url( $url );
        }
        return $url;
    }

## Using Defining Class to Call "Global" Static Methods

Code Smell / Use Instead|Because
---|------------------
**Code Smell:**<ul><li>`WPLib_Stories::latest_stories()`</li></ul>**Use Instead:**<ul><li>`MyApp::latest_stories()`, or</li><li>`WPLib::latest_stories()`</li></ul>|Calling _"global"_ methods using their defining class implies to the maintenance programmer that they should learn all the different classes in an application and their corresponding methods, which would be overwhelming. WPLib was designed to minimize this learning requirement an allow _"global"_ methods to be called using the App _"namespace"_ or the `WPLib` _"namespace"_.

## Methods that Do Too Much

Example to come: A list of posts that is not broken out to into separate methods for `_query_args()`, `_query()` and `_list()`.

## Methods that use Different Conventions than Established One

Example to come.

## Trinary Expressions with Default Value First

Example to come.

## Not Returning Null for Scalar _"No Value"_

Example to come.

Except with returning an empty array is no value is a valid result, or an instance of a declared class _(not `stdClass`)_ that is expected to not fail when dereferenced for property access or method invocation. 

## Using String Concatenation When Variable Embedding is Possible

String concatenation is fiddly and harder to read and results in longer lines. This smells bad:

    add_rewrite_tag( '%feed_source%', 
        '('. $guide_feed_sources .'|'. $show_feed_sources .'|'. $arbitrary_feed_sources . ')'
    );

This smells much nicer:

    add_rewrite_tag( '%feed_source%', 
        "({$guide_feed_sources}|{$show_feed_sources}|{$arbitrary_feed_sources})"
    );

Obviously you cannot use with constants.  _(Damn PHP.)_

## Avoid Use-Case Specific Arguments in Generic Patterns

There are many standard code patterns in WPLib but they only benefit you if you use them correctly.  Consider `get_show_list_query_args()` as in the Git changeset below.  `query_args()` is a standard pattern to be used by Lists or Queries. _(As an aside, this function's name indicates a List but there is no reason for it to include `_list` in the method name because the same `$args` could be used for a Query. Thus `get_show_query_args()` is a better name.)_

`get_show_query_args($args)` should accept an `$args` array.  If you need a more specialized function, like maybe `get_genre_show_query_args($genre_slug,$args)` then it makes sense to first have a *required* first parameter, but one that is not likely to ever need to change given the name and purpose of the function.

But `$local_or_syndicated` can easily change with business requirements, as you can see it needed to in the change set.  And including `$show_genre_slug` as the second parameter but not as part of the name of the function it is also likely to need to change.

![Avoid Use-Case Specific Arguments in Generic Patterns](https://raw.githubusercontent.com/wiki/wplib/wplib/images/avoid-non-generic-arguments-in-standard-patterns.png)

_Bottom line:_ **Design your function signatures so they rarely if ever will need to change.**

