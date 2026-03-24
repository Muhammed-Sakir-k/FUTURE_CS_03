# API Security Risk Analysis

## 📌 Overview
This project analyzes a public API to identify common security risks such as data exposure, lack of authentication, and weak access control.

## 🔧 Tools Used
- Postman
- Browser DevTools

## 🔍 API Tested
https://jsonplaceholder.typicode.com/users

## 🚨 Risks Identified
- No authentication
- Excessive data exposure
- Sensitive information leakage
- No access control

## ⚠️ Risk Levels
- Medium: Open endpoint
- High: Data exposure & access control issues

## 🛠 Remediation
- Implement authentication (JWT, OAuth)
- Apply RBAC
- Limit response data
- Enable monitoring & rate limiting

## 🎯 Outcome
This project demonstrates practical API security analysis aligned with real-world AppSec practices.
