You can use your own customized SQLite queries with VLC.
Use your preferred text editor to open a plain text file, put the valid SQLite query in it and save it with an *.sql* file extension to the **VirtualLibraryCreator** folder.
The next time you enter the VLC menu it will list your customized SQLite query. Now click **edit** to enable it, give it a proper name and maybe add other options.

This page has examples of customized SQLite statements to create VLC virtual libraries.

#### Albums with at least 3 songs and not played in the last 6 months

````
insert or ignore into library_track (library, track)
select '%s', tracks.id from tracks where tracks.album in
(select albums.id from albums join tracks on tracks.album = albums.id left join tracks_persistent on tracks.urlmd5 = tracks_persistent.urlmd5
where tracks.audio = 1 group by albums.id
having max(ifnull(tracks_persistent.lastPlayed,0)) < (strftime('%%s', 'now') - 15768000) and count(tracks.id) >= 3);
````

