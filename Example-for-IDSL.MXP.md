

	temp_wd <- tempdir()
	temp_wd_zip <- paste0(temp_wd,"/idsl_ipa_test_files.zip")
	download.file("https://github.com/idslme/IDSL.IPA/blob/main/IPA_educational_files/idsl_ipa_test_files.zip?raw=true", destfile = temp_wd_zip, mode = "wb")
	unzip(temp_wd_zip, exdir = temp_wd)
	p2l <- peak2list(path = temp_wd, MSfileName = "003.mzML")