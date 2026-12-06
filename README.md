# ApexIT Static Website on AWS S3 (Project 3)

A responsive, one-page website for a fictional managed IT services company, **ApexIT**, hosted on **Amazon S3 static website hosting** in the `ap-southeast-2` (Sydney) Region. Built and deployed by hand while studying for the AWS Certified Solutions Architect Associate (SAA-C03).

**Live demo (HTTP):** http://apexitservices-site.s3-website-ap-southeast-2.amazonaws.com

![ApexIT website running on S3](docs/06-website-live.png)

## What this project is
- A single `index.html` file containing the HTML, CSS, and a little JavaScript. There is no server and no build step.
- Sections: hero with a status card, services, business solutions, a four-step process, three plans, about, why ApexIT, FAQ, call to action, contact, and footer.
- Mobile menu, scroll fade-in animations, an FAQ accordion, and a contact form that opens the visitor's email app.
- Fonts (Manrope and Bricolage Grotesque) load from Google Fonts.

## Architecture
```
Visitor's browser
      |  HTTP (port 80)
      v
S3 static website endpoint
      |
      v
Bucket: apexitservices-site   (ap-southeast-2)
      └── index.html
```

## How it is hosted on AWS
| Setting | Choice | Reason |
|---|---|---|
| Service | S3 static website hosting | A static site is only files, so there is no server to run or patch. Cost is cents per month |
| Bucket type | General purpose | The standard kind of bucket |
| Object Ownership | ACLs disabled (bucket owner enforced) | Simpler and safer than the old ACL permission system |
| Block Public Access | Turned off for this bucket | The S3 website endpoint serves files to anonymous visitors, so the bucket must be public |
| Versioning | Disabled | Not needed for a simple site |
| Index document | `index.html` | The page served at the root address |
| Access rule | Bucket policy allowing `s3:GetObject` to everyone | Read-only access to the files and nothing else |

### Bucket policy
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForWebsite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::apexitservices-site/*"
    }
  ]
}
```
The policy allows only `s3:GetObject`, so visitors can read files but cannot list, upload, change, or delete anything.

## Screenshots
| Step | Screenshot |
|---|---|
| Create bucket: ACLs disabled and Block Public Access settings | ![Create bucket](docs/01-create-bucket-settings.png) |
| Bucket created | ![Bucket created](docs/02-bucket-created.png) |
| `index.html` uploaded (type html) | ![Files uploaded](docs/03-files-uploaded.png) |
| Block Public Access off and bucket policy saved | ![Bucket policy](docs/05-bucket-policy.png) |
| Website loaded from the S3 endpoint | ![Website live](docs/06-website-live.png) |

## Security notes
- The bucket is **public on purpose**, so it must contain **only website files**, never private data.
- The policy grants read access only (`s3:GetObject`).
- The site is served over **HTTP**, so browsers show "Not secure". This is fixed in the next step by adding CloudFront with HTTPS.
- The contact form has no backend. It opens the visitor's email app with the message prepared, and nothing is stored.

## How to update the site
1. Edit `index.html`.
2. In the S3 console, open the bucket, choose **Upload**, add the file, and confirm to overwrite.
3. Refresh the website with Ctrl + F5.

## Cost
S3 storage for one 38 KB file and a small number of requests costs a few cents a month.

## What I learned
*Draft, rewrite this in your own words before you publish.*

My first load of the site returned a `404 NoSuchKey` error. The file in the bucket was called `index.html.txt` because Windows hid the real extension when I saved it in Notepad, so S3 could not find `index.html`. I fixed it by showing file name extensions, renaming the file, and uploading it again. I also found out that the error document box had stray text in it, which caused a second error message. Finally, I learned that a static website on S3 needs two things to be public: Block Public Access turned off and a bucket policy that allows `s3:GetObject`.

## Next steps
- Add **CloudFront** for HTTPS and faster global delivery
- Make the bucket **private** again and let only CloudFront read it (Origin Access Control)
- Add a custom domain with **Route 53** and a certificate from **ACM**
- Deploy automatically with **GitHub Actions**
- Replace the email-app form with a serverless form using **API Gateway, Lambda, and SES**
