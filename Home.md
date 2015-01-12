# Nginx Upload Module 
_Note: this module is not distributed with the Nginx source._

nginx-upload-module is a [nginx](http://www.nginx.org/) web server module for handling file uploads using multipart/form-data encoding ([RFC 1867](http://www.ietf.org/rfc/rfc1867.txt)) and resumable uploads according to this protocol.

# Description
The module parses request body storing all files being uploaded to a directory specified by upload_store directive.

The files are then being stripped from body and altered request is then passed to a location specified by upload_pass directive, thus allowing arbitrary handling of uploaded files.
Each of file fields are being replaced by a set of fields specified by upload_set_form_field directive.

The content of each uploaded file then could be read from a file specified by $upload_tmp_path variable or the file could be simply moved to ultimate destination.

Removal of output files is controlled by directive upload_cleanup. If a request has a method other than POST, the module returns error 405 (Method not allowed).
Requests with such methods could be processed in alternative location via error_page directive. 

# Downloads
**Latest version:** [2.2.0](https://github.com/TBK0000/nginx-upload-module/releases)  
**Source code:** http://github.com/TBK0000/nginx-upload-module/tree/master 

# Installation
First extract the downloaded source:

    tar xvzf nginx_upload_module-2.2.0.tar.gz

then add the module to your Nginx ./configure commands:

    cd <path to nginx sources>
    ./configure --add-module=path/to/nginx-upload-module
    make
    make install