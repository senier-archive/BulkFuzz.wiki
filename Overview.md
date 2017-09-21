Steps to be done for bulk app analysis

1. Obtaining apps
   * Pull current app index from f-droid.org
   * Check for new version of index (save last handled index to database)
   * Find new apps and app versions
      * Take @id and application/package/versioncode as primary key (appid, appversion) in table `applications`
      * For all application/package in index check whether entry in DB present
      * If not: Insert new entry into DB from metadata (all relevant parts of index)
      * Download and store APK on disk

5. Testing
   * Test results are inserted into `results` table (resultid, appid, appversion, timestamp, result)
   * When testing:
       * `SELECT apps.id, ..., results.result AS result FROM apps LEFT JOIN results ON apps.appid = results.appid AND apps.versioncode = results.versioncode WHERE result IS NULL OR result = 'to-be-tested'`
       * Generate APK list from query
   * Run test script with APK list and timestamp as argument
       * TODO: Restructure log files to be per-app
       * TODO: Accept timestamp on command line
       * TODO: Read APKs from file list
       * Put log files into directory named by `<applications.apkname>/<applications.appversion>/<timestamp>/`
       * Put result.xml into log directory (contains result, timestamp)

6. Results
   * Update `results` table:
       * For every tested app:
            * Get result from result.xml for respective app from `<applications.apkname>/<applications.appversion>/<timestamp>/result.xml`
            * Insert result and timestamp into table

7. Generate website
    * Generate static page per newly tested app
        * Status: (Failed...)
        * Version X
            * Testrun 1
            * Testrun 2
            * ...
        * Version X-1
        * ...
    * Generate overview page
        * Pie chart for last test run
        * Line chart over test history
    * RSync test logs and web pages to webserver