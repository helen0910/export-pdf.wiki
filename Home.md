$pdf = new PdfModel();
//$pdf->setOption('filename', 'monthly-report'); // Triggers PDF download, automatically appends ".pdf"
$pdf->setOption('paperSize', 'a4'); // Defaults to "8x11"
$pdf->setOption('paperOrientation', 'landscape'); // Defaults to "portrait"
$array = array('3','10','20','20');
// To set view variables
$pdf->setVariables(array(
       'message' => $array
 ));
return $pdf;
