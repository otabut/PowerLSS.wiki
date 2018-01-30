Description of the PSCustomObject that must be returned by scripts :

`[pscustomobject]@{`
  `Code = <_int_>   # An integer that describe a return code. By convention, 0 should stand for no error.`
  `Status = "Failure"  # A return status : valid values are Success, Warning, Failure`
  `Message = "I want it to fail on purpose"  # A free return message`
  `RebootRequested = $False  # A boolean that indicates if computer needs to be restarted or not`
`}`