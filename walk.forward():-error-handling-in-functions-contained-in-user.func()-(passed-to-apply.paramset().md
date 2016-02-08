The following has to be re-worked into a sensible argument that supports the following statements:
1. functions must not change the format of the output.
2. functions that encounter an exception, must not change the format of the output, but only values 
   (perhaps to NAs).

[Source](https://github.com/cloudcello/quantstrat/commit/30226fbd24fb7a5aec3517322e8cc2695252adcc#diff-94884ff4751ba869d47016eb6d8867a7R88)
# **___The following comment belongs in a manual (selectively)___**
# FIXME: This is a temporary hack. Functions must handle exceptions
# themselves and produce NAs in exceptional cases. Because
# rbind() within apply.paramset() needs a variable _name_
# which cannot be given if a function simply returns NA upon failure
#
# So, once again, exceptions must be handled within functions !
# And functions must return NAs (where applicable)
#
# rbind() function that binds all the results in "apply.paramset()"
# should have results for all the combos, even if some fail.
# the user must not spend time figuring out where one of the
# results disappeared
#
# Alternatively, one may simply use NA's here instead of NULL
# and bind as is without proper column names simply using existing
# column names in the apply.paramset results$user.func dataframe
# http://stackoverflow.com/questions/19297475/simplest-way-to-get-rbind-to-ignore-column-names
# However, if the initial results$user.func() data frame row
# contains results from a failed attempt to calculate user.func(),
# this approach will not work. So this approach is not acceptable.
#
# Conclusion: handle errors within functions themselves and
# assign proper names to the output so combine function
# combines them properly. Until then, this hack will simply
# omit failed tests simply by supplying NULL instead of NA (which
# would be most appropriate)
#
# -----------------------------------------------------------------#
# This hack could be improved: ES does not change the name of
# the output field in the dataframe, so we could simply assign
# the same "name" to the variable "my.es"; however, there could be
# exceptions in other functions, where we would not be able to
# know what field names the function produces, so we better
# return to fixing error handling within functions themselves.
# -----------------------------------------------------------------#