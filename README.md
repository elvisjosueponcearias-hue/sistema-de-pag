using System;
using System.Globalization;

namespace SistemaDePagos
{
    public interface IMetodoPago
    {
        string Nombre { get; }
        string FormatearTotal(double montoBase);
    }

    public class PagoEfectivo : IMetodoPago
    {
        public string Nombre => "Pago en efectivo";
        public string FormatearTotal(double montoBase) => $"RD${montoBase:0.##}";
    }

    public class PagoTarjeta : IMetodoPago
    {
        private const double Recargo = 0.03;
        public string Nombre => "Pago con tarjeta";
        public string FormatearTotal(double montoBase)
        {
            double total = montoBase * (1 + Recargo);
            return $"RD${total.ToString("0.00", CultureInfo.InvariantCulture)}";
        }
    }

    public class PagoTransferencia : IMetodoPago
    {
        public string Nombre => "Pago por transferencia";
        public string FormatearTotal(double montoBase) => $"RD${montoBase:0.##}";
    }

    class Program
    {
        static void Main()
        {
            Console.Write("Ingrese el monto del pago: ");
            string? entrada = Console.ReadLine()?.Replace(',', '.');

            if (!double.TryParse(entrada, NumberStyles.Any, CultureInfo.InvariantCulture, out double monto) || monto < 0)
            {
                Console.WriteLine("Monto no válido.");
                return;
            }

            IMetodoPago[] metodos =
            {
                new PagoEfectivo(),
                new PagoTarjeta(),
                new PagoTransferencia()
            };

            Console.WriteLine("\n--- SISTEMA DE PAGOS ---");
            foreach (var metodo in metodos)
            {
                Console.WriteLine($"{metodo.Nombre}: {metodo.FormatearTotal(monto)}");
            }

            Console.WriteLine("\nPresione una tecla para salir.");
            Console.ReadKey();
        }
    }
}

<img width="991" height="396" alt="image" src="https://github.com/user-attachments/assets/d5818833-b25f-4975-b851-c290f6fc9f04" />
