Note that this project is (as of this writing) under heavy development, so everything here might be heavily outdated by now.

# General

## Challenges

The legacy data contains a lot of cruft that has accumulated over the years. Most fields can be null or empty, and there are many orphaned records, phone numbers can contain random text, and there is a lot of duplication in the data. Sometimes it is that way for a somewhat acceptable reason, sometimes the original developers seem to have erred, sometimes the users have come up with a creative solution to a problem that the original developers couldn't foresee, and often it's just a simple typo.

## Solutions

* Ask the users! This is the most important step, because only they know for sure if data is even needed or not. You don't want to be wasting time importing data that nobody actually needs.
* Detecting bad data during the import. In the importer the `orphans` dictionary is an example of this.
* Remove, but don't be destructive. For example, if a phone number contains text, remove it and add it as a comment instead. This way users can see comments that are in the phone number field in the comments section (where they probably belong for now), while getting more proper data in the phone number fields.
* Compiling lists of entries that need to be fixed manually by the data input team. This could include lists of lease ID's.