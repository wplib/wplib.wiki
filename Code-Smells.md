A key aspect of WPLib is a set of coding conventions designed to make coding more repeatable and to reduce the chance of implemented a less-than-ideal architecture.  Thus the following is a list of the code smells we have documented:

## Class constants with more than two segments

`WPLib_Person::POST_TYPE` has two segments. `WPLib_Person::HEADSHOT_CROP_META_KEY` has four. This 2nd example indications that headshots are probably distinct from people and they should be handled separately.  This example also indicates that crops are distinct from headshot and they _also_ should be handled separately. 

## Using a suffix that is not well-known
An example would be `WPLib::get_trending_story_arrays()`; what is an `arrays()`?  How can we be clear by looking at code what that would mean?

> Need to add list of well-know suffixes.

## Using a well-known suffix in a non-standard manner
Example TBD

## Enough words to be clear, but no more words than necessary

`WPLib_Stories::get_latest_from_syndication_story_query_args()` has too many works.  Use `WPLib_Stories::get_latest_syndication_story_query_args()` instead.

## Escaping/Sanitizing in Model methods instead of View Methods

The following is uses `esc_url()` where it should not. Doing so disallows being about to access the raw value.

    function primary_audio_url(){
        $url = null;
        if( $this->has_post() ){
            $url = get_post_meta( $this->ID(), 'wplib_audio_url', true);
            $url = esc_url( $url );
        }
        return $url;
    }

