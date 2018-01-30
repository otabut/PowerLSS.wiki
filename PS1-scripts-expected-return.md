Description of the PSCustomObject that must be returned by scripts :

* Code = <_int_>   # An integer that describe a return code. By convention, 0 should stand for no error.
* Status = <_string_>  # A return status : valid values are Success, Warning, Failure
* Message = <_string_>  # A free return message
* RebootRequested = <_boolean_>  # A boolean that indicates if computer needs to be restarted or not
