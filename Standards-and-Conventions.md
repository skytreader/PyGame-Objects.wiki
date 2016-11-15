For compliance of the rest of the codebase.

# Geometric Points

When a method or function requires geometric point as input, take in a tuple so as to make it easily extendable for higher-dimensions.

They will always be specified as (width, height) for sizes or (row, col) for actual coordinates.

An exemption is when the class/method requiring it already makes explicit assumptions on the dimensionality of data.