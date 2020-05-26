Lorre and Conseil both can show [slightly] different behaviour based on the values exposed via Environment Variables on the system where they live in.

Here we collect the most relevant:

 * `LORRE_FAILURE_IGNORE` - if set to `yes` or `true`, will not stop the Lorre sync process in the face of generic failures to download blocks/operations/accounts data, independently of the cause, unless some critical process error was encountered (which will stop the running process anyway).  
   If the var is not set, the process will stop at the first error encountered.
 * `LORRE_BIG_MAPS_LOG_LEVEL` - will change the log-level used to output messages from the BigMapsOperations.  
   Generally set to `INFO`, turning the log to `DEBUG` will show a much more detailed description of what will be done for each block's operations involving storage of big maps data.  
   This comes handy, e.g., to gain additional insight of what's happening in case of Lorre sync failures on one of the infra environments, requiring a simpler env change to turn on detailed logging.
 * `LORRE_TNS_LOG_LEVEL` - essentially the same as for BIG_MAPS but used to log descriptions of operations related to the TNS contract. (see also [TNS configuration](https://github.com/Cryptonomic/Conseil/wiki/Configuring-Conseil#tezos-name-service))
 * `ASYNC_LOG_LEVEL` - Changes log level of the Conseil/Lorre. Default `INFO`
 * `JSON_LOG_LEVEL` - Changes log level in JSON format for Conseil/Lorre. Default `OFF`


