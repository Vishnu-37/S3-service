# s3-hosting-visual

Animated guide to S3 static website hosting with object ACLs and no bucket policy. #BuildwithVishnu

> Learning only. In production, keep ACLs disabled and use CloudFront with Origin Access Control. Never put secrets in a public bucket.

## Steps and commands

### 1. Bucket and files
Vishnu has a shop (bucket) and three items on his computer to show in the window. A bucket in ap-south-1 (Mumbai) needs a globally unique name. Files become objects.

```
Files: site/index.html, site/error.html, site/style.css
```

### 2. Console
Vishnu builds the shop, lifts part of the shutter and puts a sticker on each item. Object Ownership allows ACLs. Website hosting names the index and error documents.

```
1. Create bucket: ACLs enabled, Bucket owner preferred
2. Untick Block all public access, re-tick the two bucket policy settings, acknowledge
3. Upload the files
4. Properties > Static website hosting > Enable: index.html, error.html
5. Objects > select all > Actions > Make public using ACL
```

### 3. AWS CLI
The same shop setup, typed as commands. Run aws configure (or aws sso login) first. Replace BUCKET with your name.

```
aws s3api create-bucket --bucket BUCKET --region ap-south-1 --create-bucket-configuration LocationConstraint=ap-south-1
aws s3api put-bucket-ownership-controls --bucket BUCKET --ownership-controls "Rules=[{ObjectOwnership=BucketOwnerPreferred}]"
aws s3api put-public-access-block --bucket BUCKET --public-access-block-configuration BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3 website s3://BUCKET --index-document index.html --error-document error.html
aws s3 cp ./site s3://BUCKET --recursive --acl public-read
```

### 4. CloudShell
Vishnu uses a ready terminal inside AWS, so he keeps no keys on his computer. Needs the bucket setup from step 2 or 3. CloudShell uses your signed-in permissions. Zip the site folder, then use Actions > Upload file.

```
unzip site.zip
aws s3 sync ./site s3://BUCKET --acl public-read
# sync skips unchanged files and does not repair their ACLs
```

### 5. Python boto3
A small script stocks the window and labels each item correctly. Needs the bucket setup, boto3 and AWS credentials. ContentType tells the browser how to show a file.

```
import boto3, mimetypes, pathlib
s3 = boto3.client("s3")
for f in pathlib.Path("site").iterdir():
    s3.upload_file(str(f), "BUCKET", f.name, ExtraArgs={
        "ACL": "public-read",
        "ContentType": mimetypes.guess_type(f.name)[0] or "application/octet-stream"})
```

### 6. ACL and public access
The shutter must allow stickers, and every item needs its own. BlockPublicAcls and IgnorePublicAcls are off. Both policy settings stay on. There is no bucket policy. Account or organisation settings can still block access. New uploads are private unless given public-read.

```
aws s3api get-public-access-block --bucket BUCKET
aws s3api get-object-acl --bucket BUCKET --key index.html
```

### 7. Common errors
When a visitor cannot see the window, check these. The website endpoint and the REST endpoint are different addresses.

```
403 AccessDenied: make the object public; check Block Public Access
AccessControlListNotSupported: enable ACLs in Object Ownership
NoSuchWebsiteConfiguration: enable static website hosting
File downloads: upload again with the right Content-Type
XML or no index page: use the s3-website endpoint, not the REST one
Missing page gives 403, not 404: expected without public list permission; the error page still works if public
```

### 8. Complete workflow
A visitor finds the address, passes the checks and sees the front display. Browser > Internet > website endpoint > Block Public Access > object ACL > index.html. This endpoint is HTTP only.

```
http://BUCKET.s3-website.ap-south-1.amazonaws.com

Cleanup (deletes everything):
aws s3 rb s3://BUCKET --force
```

## Legend
Key: authentication. Box: upload. Envelope: HTTP request. Green check: allowed. Red cross: blocked. Lock: access filtering. Magnifying glass: troubleshooting.

## Run locally
`python -m http.server 8000`, then open http://localhost:8000

## Deploy to GitHub Pages
Push these files to a repository, open Settings > Pages, choose Deploy from a branch, main, / (root).

## Structure
- index.html
- css/style.css
- js/app.js
- site/ (sample website to upload to S3)
- .nojekyll, LICENSE, README.md

## Customise
Edit the steps array and diagram in js/app.js, and colours in css/style.css.

## Cleanup
`aws s3 rb s3://BUCKET --force` permanently deletes the bucket and its objects (versioned buckets need all versions removed first).
