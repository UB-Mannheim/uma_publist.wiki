This is information for people who want to help improving _publist4ubma2_.

## Open Tasks

* Fix code for TYPO3 v8. Currently, TYPO3 v7 is supported, but the newer versions fail with runtime errors.
* Support other EPrints repository. Currently only [MADOC](https://ub-madoc.bib.uni-mannheim.de/) from Mannheim University Library is supported.
* Support more than one EPrints repository. This would be useful for institutions with several EPrints installations (for example MADOC and MADATA at Mannheim).

## Debugging

Disabling the TYPO3 cache helps during code development and debugging because otherwise the cache has to be flushed often after code changes. This TypoScript code disables the cache when it is added to your root template:

    config {
        no_cache = 1
        # ...
    }

Useful code snippets:

    # Dump a variable.
    \TYPO3\CMS\Extbase\Utility\DebuggerUtility::var_dump($myvar);

    # Add a debug message.
    $this->debugger->add('My debug message');
