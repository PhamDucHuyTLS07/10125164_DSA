# Đề bài: 912. Sort an Array
Given an array of integers nums, sort the array in ascending order and return it.
You must solve the problem without using any built-in functions in O(nlog(n)) time complexity and with the smallest space complexity.

# Xác định Input/Output
+ Input: Một mảng chứa một dãy số với n phần tử số tự nhiên
+ Output: Một mảng chứa một dãy số tăng dần

# Xác định giải thuật
+ Sử dụng giải thuật sắp xếp Bubble Sort (Sắp xếp nổi bọt) 

# Mã giả:
Bubble Sort (a, n)
    lặp với i từ 0 đến n - 2
        lặp với j từ 0 đến n - i - 2
            nếu a[j] > a[j + 1] thì
                swap(a[j], a[j + 1])

# Viết demo cho 1 array có ít nhất 5 phần tử
'''csharp
using System;

class Program
{
    static void Main()
    {
        int[] a = { 5, 3, 8, 2, 4 };
        int n = a.Length;

        for (int i = 0; i < n - 1; i++)
        {
            for (int j = 0; j < n - i - 1; j++)
            {
                if (a[j] > a[j + 1])
                {
                    int temp = a[j];
                    a[j] = a[j + 1];
                    a[j + 1] = temp;
                }
            }
        }
        Console.WriteLine("Mang sau khi sap xep:");

        for (int i = 0; i < n; i++)
        {
            Console.Write(a[i] + " ");
        }
    }
}
'''
# Trình bày bằng ngôn ngữ tự nhiên
+ Đầu tiên tạo mảng có 5 phần tử, sau đó dùng vòng for i từ 0 đến n - 1 để duyệt từ đầu đến phần tử gần cuối để kiểm tra số phần tử cần duyệt
+ vòng for j đi từ 0 đến n - i - 1 dùng để so sánh các phần tử liền kề và giảm đi 1 lần so sánh khi 1 phần tử lớn nhất hoặc nhỏ nhất đứng cuối. 
+ Nếu như phần tử a[j + 1] < a[j] thì đổi chỗ cho nhau, nếu ko thì giữ nguyên và dịch sang phải cho đến cuối mảng và tiếp tục cho đến khi không còn phần tử để so sánh
