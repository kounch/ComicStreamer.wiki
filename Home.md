He!

Is skips *.bmp files (does not scan no warning)

It crashes on encrypted pdf, see https://github.com/beville/ComicStreamer/issues/37

No error handling round

    def getArchiveFilenameList( self ):
        out = []
        pdf = PdfFileReader(open(self.path, 'rb'))
        for page in range(1, pdf.getNumPages() + 1):
            out.append("/%04d.jpg" % (page))
        return out

2016-05-13 08:13:02,986 - INFO - NEW -- to_remove size [0]
2016-05-13 08:13:03,040 - INFO - Monitor: Removing missing or modified files from db (0 files)
2016-05-13 08:13:03,040 - INFO - Monitor: 76764 new files to scan...
2016-05-13 08:14:01,191 - ERROR - Could not open static file '/Users/Tristan/Desktop/ComicStreamer.app/Contents/MacOS/static/comicbook/js'
PdfReadWarning: Xref table not zero-indexed. ID numbers for objects will not be corrected. [pdf.py:1707]
2016-05-13 08:24:17,937 - ERROR - Could not open static file '/Users/Tristan/Desktop/ComicStreamer.app/Contents/MacOS/static/comicbook/js'
Exception in thread Thread-1:
Traceback (most recent call last):
  File "threading.py", line 801, in __bootstrap_inner
  File "threading.py", line 754, in run
  File "comicstreamerlib/monitor.py", line 82, in mainLoop
  File "comicstreamerlib/monitor.py", line 264, in dofullScan
  File "comicstreamerlib/monitor.py", line 166, in getComicMetadata
  File "comicapi/comicarchive.py", line 710, in seemsToBeAComicArchive
  File "comicapi/comicarchive.py", line 867, in getNumberOfPages
  File "comicapi/comicarchive.py", line 843, in getPageNameList
  File "comicapi/comicarchive.py", line 584, in getArchiveFilenameList
  File "PyPDF2/pdf.py", line 1131, in getNumPages
PdfReadError: File has not been decrypted

also same for broken images....

Exception in thread Thread-1:
Traceback (most recent call last):
  File "threading.py", line 801, in __bootstrap_inner
  File "threading.py", line 754, in run
  File "comicstreamerlib/monitor.py", line 82, in mainLoop
  File "comicstreamerlib/monitor.py", line 264, in dofullScan
  File "comicstreamerlib/monitor.py", line 194, in getComicMetadata
  File "comicstreamerlib/utils.py", line 171, in resize
  File "PIL/Image.py", line 1798, in thumbnail
  File "PIL/Image.py", line 1538, in resize
  File "PIL/ImageFile.py", line 218, in load
IOError: image file is truncated (5 bytes not processed)

http://stackoverflow.com/questions/26242952/pypdf-2-decrypt-not-working/26243460