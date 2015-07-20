## 1   Bill Generator
We want to create a telecommunication bill for a customer from screen inputs:
    <billing_date>
    Dear <firstname> customer:
    The following is this month's billing details.
    
    Bill cycle: from <date1> to <date2>
    
    Base plan:..........................<base>
    Local calls:........................<local>
    International calls:................<int>
    Tax: (<base>+<local>+<int>)*9%......[tax]
    Total:..............................[total]
    
    
    Please pay the above total by <pay_date>.
    
    Billing Department
    One Telecommunication
In the above example bill, texts in <> will be replaced by the actual information. You will use `cin` to obtain these information from the terminal and then output the complete email. The following is an example run: Note that [tax] and [total] are calculated by your program.

    August 2nd, 2014
    Dear Peta customer:
    The following is this month's billing details.
    
    Bill cycle: from 07/01/2014 to 08/01/2014

    Base plan:..........................0.00
    Local calls:..........................00
    International calls:................5.00
    Tax: (0.00+.00+5.00)*9%.........30
    Total:..............................6.30
    
    
    Please pay the above total by 08/12/2014.
    
    Billing Department
    One Telecommunication
Please write a program to generate above bill.