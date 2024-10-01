# Source Dataset

The source dataset must already be online - the allocator must be able to browse to and observe any part of that dataset at their discretion. The dataset must be accessible for any web viewer without gating on credentials.

# Accessibility of Stored Data

* The data stored must be available via spark checking, and through manual retrieval attempts by the pathway operators
* The data must be accessible (for retrieval) from at least two distinct geographic locations

# Formatting of Stored Data

* There must be clear documentation provided on how the data is prepared / transformed between the source data set and the data stored in filecoin
* Deals / Pieces stored to filecoin should be full - there should not be significant 'slack' or 'padding' in stored data
* Individual semantic items of the data should be able to be individually referenced / accessed.
* When a piece is downloaded from the stored dataset, there must be a way to identify what part of the original dataset that piece represents and confirm that it is indeed valid data from the dataset.  (this could be e.g. provided via a log file indicating the mapping of offsets / files into stored deals)



# Uniqueness

Applications from a client that the pathway has not already worked with must be for a dataset that is not currently presently stored on filecoin. If a client has demonstrated their ability to host a dataset that is retrievable and meets pathway policies, they may then be approved to store a dataset already on filecoin if currently stored copies are not accessible or the client demonstrates other deficiencies with the existing copies.