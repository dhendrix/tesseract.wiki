Welcome to my Tesseract branch!

Please visit the main Tesseract repository here: https://github.com/tesseract-ocr

# What #

This is a branch of Tesseract at b68be44 with one modification: The addition of an optional command-line argument to take a second image file.

# Why #

* I wanted to use Tesseract to generate OCR data for a "cleaned-up" image, but I wanted the final searchable PDF to use my original scanned image. This means I don't have to keep a spare copy of the original image in case I need to print or share it in the future.
* In my experience, cleaning up the PDF helped increase OCR accuracy significantly.
* I had difficulty generating a searchable PDF with raw hOCR data and using other tools such as hocr2pdf.
* Tesseract is already capable of generating a searchable PDF. Making it output a searchable PDF that used the original image seemed like the easiest way to get what I want.

# How #

Simply use the "--visible-pdf-image argument to specify the image you wish to appear in the output PDF.

Example: tesseract -l eng --visible-pdf-image "original_image.pnm" "cleaned_up_image.pnm" out pdf

This will give you a PDF that is searchable

To clean up the original image I suggest "mogrify -trim" from ImageMagick to cut off excess whitespace at edges (especially for scanned images) and textcleaner from Fred's ImageMagick scripts: http://www.fmwconcepts.com/imagemagick/textcleaner/index.php