## Introduction

Run out of box PHP contact us script, It does not need modification, it will detect the domain and send email containing the contact message to info@yourdomain. Whatever fields are in your form will be detected and be sent with email.

## Background

Lots of contact us scripts are available over the internet. To use any other script, the modification of the PHP file is needed.

This script is very useful to those who do not know PHP and to the beginners of PHP.

## Using the Code

Upload the _script_ folder to your www root directory.

#### From Action

<pre lang="html"><form action="contact2us/send.php" method="POST"></pre>

#### Fields Names

<div>Use `from_email`, `from_name`, `subject`, `message` and `captcha` as main fields' names in your form.</div>

#### Captcha

<div>If you don't wish to use captcha, then no change is needed and the 1<sup>st</sup> line of code will be:</div>

<pre lang="php">$captcha = false;</pre>

<div>If you wish to use captcha, then change the 1<sup>st</sup> line of code to be:</div>

<pre lang="php">$captcha = true;</pre>

To use captcha, include the following in your form:

<pre lang="php"><img src="contact2us/captcha_code_file.php?rand=<?php echo rand(); 
?>" id='captchaimg' ><br>

Enter the code above here : <input id="captcha" 
name="captcha" type="text"><br></pre>

#### Thank you url

Put your own `$thank_you_url` in the 2<sup>nd</sup> line of the code.

## What Does This Script Do?

*   Check the referrer page and stop the script if it is called directly:

    <pre lang="php">$REFERER = $_SERVER['HTTP_REFERER'];
    if(!preg_match("@^http:\/\/(www\.)?$domain\/@",$REFERER)){
                    die("This page can't be call directly");
    }</pre>

*   Validate user email and user name to prevent injecting wrong command in the header parameter of the mail function:

    <pre lang="php">if(!$from_email) $from_email = "web_page@$domain";
    if (!filter_var($from_email, FILTER_VALIDATE_EMAIL)) {
                    $Err .= 'Invalid email format<br>';
                    $from_email = "web_page@$domain";
    }</pre>

*   Validate subject and encode it if needed to prevent send failure:

    <pre lang="php">if ($subject && !preg_match('/^[A-Za-z ]+$/',$subject)){
                    $subject = "=?UTF-8?B?".base64_encode($subject)."?=";
    }</pre>

*   Store captcha in session and compare it with variable
*   Seek all posted variables

    <pre lang="php">foreach ($_POST as $key => $value)
    {
        $value = htmlspecialchars($value);
        $message_html .= "<h2>$key</h2><p>$value</p>";
    }</pre>

*   Send the message in html utf-8 format to be compatible with most languages
*   Redirect to thank you URL

    <pre lang="php">header('Location: '. $thank_you_url);</pre>

## PHP Mailing Technique

There are many mailing technique in PHP; PEAR Mail, PHP Mailer and mail function. However we just use mail function as it is old, common and simple.

## PHP Email Validation

#### PHP FILTER_SANITIZE_EMAIL Filter

Remove all illegal characters from an email address:

<pre lang="php">$from_email = filter_var($from_email, FILTER_SANITIZE_EMAIL);</pre>

#### PHP FILTER_VALIDATE_EMAIL Filter

Check if the variable $email is a valid email address:

<pre>if (!filter_var($from_email, FILTER_VALIDATE_EMAIL)) {                    
    $Err .= 'Invalid email format<br>';               
    $from_email = "web_page@$domain";
}
</pre>

#### Validate email in PHP using regular expression:

<pre lang="php">$pattern = '/^[\w.-]+@[\w.-]+\.[A-Za-z]{2,6}$/';
if(!preg_match($pattern, $from_email)){ 
    $Err .= 'Invalid email format<br>';               
    $from_email = "web_page@$domain";
}
</pre>

## What is the Next Step?

Setting the max email could be sent for a single IP per hour.

If you have any suggestion to this section or to improve the script; please write it in the comments to be included in the next version.