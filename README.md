# Check-Armstrong-Range
Write a function to find Armstrong numbers in a given range.  Input: 100 to 1000 Output: [153, 370, 371, 407]

#include <vector>
using namespace std;

vector<int> findArmstrongRange(int start, int end) {
    vector<int> result;
    for (int num = start; num <= end; num++) {
        // count the digits
        int digits = 0;
        int temp = num;
        while (temp > 0) {
            digits++;
            temp /= 10;
        }

        // add up each digit raised to the power of the digit count
        int sum = 0;
        temp = num;
        while (temp > 0) {
            int d = temp % 10;
            int power = 1;
            for (int i = 0; i < digits; i++) {
                power *= d;
            }
            sum += power;
            temp /= 10;
        }

        if (sum == num) {
            result.push_back(num);
        }
    }
    return result;
}
