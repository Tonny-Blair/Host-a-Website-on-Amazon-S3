<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Host a Website on Amazon S3

**Project Link:** [View Project](https://nextwork.ai/projects/70e2d059-31ab-5f67-8c58-f5edbd451140)

**Author:** Blair

---

## Introducing Today's Project!

### Project overview

In this project, I will demonstrate... I'm doing this project to learn Host a Website on Amazon S3.

### Tools and concepts

Services I used were Amazon S3  Key concepts I learnt include buckets and ACLs.

### Time, challenges, and wins

This project took me approximately 1hr.

### ❤️ Thanks for doing this project!

I chose to do this project today because i want to be a cloud engineer.

## How I Set Up an S3 Bucket

### What I did in this step

In this step, I will Create a storage space for my website files.

### How long it took to create the bucket

Creating an S3 bucket took me 10mins

### Region selection

The Region I picked for my S3 bucket was Europe (Stockholm) eu-north-1, because it was the default one.

### Understanding bucket name uniqueness

S3 bucket names are globally unique! This means no two buckets with the same name.

![How I Set Up an S3 Bucket](https://nextwork.ai/blair/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_ba6d42ad)

## Upload Website Files to S3

### What I did in this step

In this step, I will Download an HTML file that sets up your website.

Download a zip file of images for your website.

Upload both files into your S3 bucket.

### Files I uploaded

I uploaded two files to my S3 bucket - they were index.html and a folder.

### How the files work together

Both files are necessary for this project as objects.

![Upload Website Files to S3](https://nextwork.ai/blair/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_a265af88)

## Static Website Hosting on S3

### What I did in this step

In this step, I will Configure my S3 bucket for static website hosting to visit my public website link.

### Understanding website hosting

Website hosting means it is stored somewhere you can access it thru the web.

### How I enabled website hosting

To enable website hosting with my S3 bucket, I enabled it.

### Access Control Lists (ACLs)

An ACL is a set of rules that decides who can get access to a resource. enabled.

![Static Website Hosting on S3](https://nextwork.ai/blair/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_c22c54c0)

## Bucket Endpoints

### Understanding bucket endpoint URLs

Once static website is enabled, S3 produces a bucket endpoint URL, which is link for your website.

### What I saw when I tested the endpoint

When I first visited the bucket endpoint URL, I saw error page. The reason for this error was due to blocked public access.

![Bucket Endpoints](https://nextwork.ai/blair/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_22ce4daf)

## Success!

### What I did in this step

In this step, I will\
Make my website files in S3 publicly accessible.

See my website live on the internet!

### How I resolved the 403 error

To resolve this 403 Forbidden error, I made bucket public using ACL.

### ✅ What were the key services and concepts you learnt in this project?

Services I used were Amazon S3 Key concepts I learnt include buckets and ACLs.

### ✅ How long did it take you to complete this project?

This project took me approximately 1hr.\
The most challenging part was navigating unfamiliar GUI.\
 It was most rewarding to see the website live.

### ❤️ Thanks for doing this project!

I chose to do this project today because i like cloud engineering. Something that would make learning with NextWork even better is more projects like this.

![Success!](https://nextwork.ai/blair/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_5d4474f9)

## Bucket Policies

### What I did in this extension

In this project extension I'm about to

Set up a bucket policy that stops people from deleting your index.html file.

Test your policy.

Showcase your secret mission in your project documentation.

### Understanding bucket policies

An alternative to ACLs are bucket policies, which are  list of rules that decides who can access your Amazon S3 files.

![Bucket Policies](https://nextwork.ai/blair/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_sm2sm2sm)

### What my bucket policy does

My bucket policy is a list of rules that decides who can access your Amazon S3 files.

I tested this by deleting an object and saw a failed message.
