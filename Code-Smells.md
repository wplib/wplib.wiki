A key aspect of WPLib is a set of coding conventions designed to make coding more repeatable and to reduce the chance of implemented a less-than-ideal architecture.  Thus the following is a list of the code smells we have documented:

## Class constants with more than two segments

`WPLib_Person::POST_TYPE` has two segments. `WPLib_Person::HEADSHOT_CROP_META_KEY` has four. This 2nd example indications that headshots are probably distinct from people and they should be handled separately.  This example also indicates that crops are distinct from headshot and they _also_ should be handled separately. 

## Using a suffix that is not well-known
An example would be `WPLib::get_trending_story_arrays()`; what is an `arrays()`?  How can we be clear by looking at code what that would mean?

> Need to add list of well-know suffixes.

## Using a well-known suffix in a non-standard manner
Example TBD

## Use the right number of words for identifiers
It is important to be clear and explicit so use enough to be clear, but using more words in identifiers just adds to complexity. For example:

Use this<br>Instead of this|Because
---|-----------
`WPLib_Stories::get_latest_syndication_story_query_args()`<br>`WPLib_Stories::get_latest_from_syndication_story_query_args()`|`_from` adds no value
`$story->audio_url()`<br>`$story->primary_audio_url()`|`primary` is assumed. Using `primary` also means someone will need to learn `primary_audio_url()` vs. being able to just guess `audio_url()`.  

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

