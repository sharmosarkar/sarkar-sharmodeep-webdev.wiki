At MusicHub I have used 4 different APIs

1) itunes API -- for Track Search (with playable preview)
2) MusicXMatch API -- for Lyrics connected to the tracks rendered by iTunes
3) MusicGraph API -- for Artist Search
4) wikipedia media API -- to resolve the Artist image file url (obtained from MusicGraph API) to give an actual web URl for artist image

To Test MusicGraph API and wikipedia media API :::

1) Click on the Search button on the top nav-bar
2) Type 'Shakira' in the input text box
3) Click on the button "By Artist"
4) The Artist information is rendered on the list
5) Now Clicking any of the result will take you to the artist details page

To Test iTunes API and MusicXMatch API ::

1) Click on the Search button on the top nav-bar
2) Type 'November Rain' in the input text box
3) Click on the button "By Track"
4) Click on the "Lyrics" button
The lyrics for 'November Rain' shows up
5) Click on the playable button, the preview should start playing
6) Click on the download button, a file should get downloaded which is the playable preview of 'November Rain'