# Deployment Guide

This document outlines how the Yayin AI Lab website is hosted and deployed.

## Hosting Provider

The website is currently deployed on **Vercel**. Vercel provides seamless integration with Next.js, automatically handling Edge caching, image optimization, and serverless function deployment.

## Current Environment

> [!NOTE]
> **Active Branch:** `v3`
> **Environment:** Development / Preview

Currently, the primary working version of the site is deployed from the `v3` branch on GitHub. It is running in a dev/preview state while the redesign is being finalized.

## Deployment Workflow

Because the project is linked to Vercel, the CI/CD pipeline is fully automated:

1. **Development**: Work locally and push your changes to your feature branch.
2. **Preview**: Pushing to any branch other than `main` (like `v3`) automatically triggers a Preview Deployment in Vercel. Vercel will generate a unique preview URL.
3. **Production**: Merging code into the `main` branch will automatically trigger a Production Deployment. *(Note: Currently, we are relying on `v3` for the active preview).*

## Environment Variables

At this stage, the project operates entirely on local MDX files and does not require complex environment variables (like Database connection strings or CMS API keys) to build successfully. If external integrations are added later, they must be configured in the Vercel project settings.
