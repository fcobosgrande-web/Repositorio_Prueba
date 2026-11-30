public class Repositorio_Prueba {

    private int precio;
    private int periodo;

    public Subscripcion(int p, int n) {
        precio = p;
        periodo = n;
    }

    public double precioPorMes() {
        if (periodo <= 0 || precio <= 0) return 0;

        double r = (double) precio / (double) periodo;

        return Math.ceil(r) / 100;
    }
}
