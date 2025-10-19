## Hanging
|Serial number|Issue link|Symptom|Root cause|Exposure condition|Fix strategy|
|   :---:   |    :---:   |   :---:   |     :---:    |     :---:    |    :---:   |
|1|[ID: 4477](https://github.com/argotorg/solidity/issues/4477)|Hanging|Incorrect analysis mechanism for numeric literals in scientific notation.|Writing an expression containing a very large number.|Corrected rational number literal parsing logic.|
|2|[ID: 10732](https://github.com/argotorg/solidity/issues/10732)|Hanging|Missing validation checks for constant self-references in assembly blocks.|A self-referencing constant is directly referenced in a subsequent assembly block.|Corrected loop constant access logic in inline assembly, added loop checks, and reported errors.|
