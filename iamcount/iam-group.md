terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "6.22.1"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_iam_user" "bob" {
  name = "bob"
}

resource "aws_iam_group" "developers" {
  name = "developers"
}

resource "aws_iam_user_group_membership" "dev_membership" {
  user = aws_iam_user.bob.name
  groups = [
    aws_iam_group.developers.name,
  ]
}
